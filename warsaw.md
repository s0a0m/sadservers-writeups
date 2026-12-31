# Apunte: Escenario Warsaw (Go, Prometheus y Docker Compose)

## 1. Objetivo y estado inicial

* **Objetivo:** Lograr que el endpoint `http://localhost:9000/metrics` de una aplicación en Go devuelva `HTTP 200 OK` para que Prometheus pueda recolectar (*scrapear*) sus métricas.
* **Arquitectura (`~/app/docker-compose.yaml`):**
  * `golang-app`: aplicación en Go compilada desde `Dockerfile.app`, expuesta en el puerto `9000`.
  * `prometheus`: contenedor `prom/prometheus` en el puerto `9090`, con `prometheus.yml` montado en `/etc/prometheus/prometheus.yml`.
* **Síntoma inicial:**
  * `curl -i localhost:9000/metrics` devolvía **`HTTP/1.1 405 Method Not Allowed`**.

---

## 2. Causa raíz

1. **Método HTTP incorrecto en la API (`main.go`):**
   La ruta `/metrics` estaba registrada con `gorilla/mux` aceptando solo peticiones `POST`:
   ```go
   router.Handle("/metrics", promhttp.Handler()).Methods("POST")
   ```
   Prometheus realiza el *scrape* mediante peticiones **`GET`**, por lo que el router rechazaba la consulta con `405 Method Not Allowed`.

2. **Binario compilado en build-time (`Dockerfile.app`):**
   El `Dockerfile.app` compila el ejecutable durante la construcción de la imagen (`RUN go build -o main .`) y corre `/app/main`. Por eso, editar `main.go` en el host **no actualiza** la aplicación en ejecución (aunque el directorio esté montado como volumen): es obligatorio reconstruir la imagen del contenedor.

---

## 3. Resolución paso a paso

1. **Inspeccionar contenedores, logs y código:**
   ```bash
   docker ps
   curl -i localhost:9000/metrics
   cat ~/app/main.go
   ```

2. **Corregir el método HTTP en `main.go` de `POST` a `GET`:**
   ```bash
   sed -i 's/Methods("POST")/Methods("GET")/' ~/app/main.go
   ```

3. **Reconstruir y recrear el contenedor `golang-app`:**
   ```bash
   cd ~/app
   docker compose up -d --build golang-app
   ```

4. **Validar el endpoint y el script de verificación:**
   ```bash
   curl -i localhost:9000/metrics
   /home/admin/agent/check.sh
   ```

---

## 4. Nota adicional: configuración de `prometheus.yml`

Aunque `check.sh` solo valida que `localhost:9000/metrics` responda `200 OK`, el archivo `~/app/prometheus.yml` también presentaba tres errores que en un entorno real impedirían el *scrape*:

* `metrics_path: /prometheus` → debía ser `/metrics`.
* Host `golang` → en Docker Compose el servicio se llama `golang-app`.
* Puerto `8000` → la app escucha en el `9000`.

Configuración corregida:
```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: golang
    metrics_path: /metrics
    static_configs:
      - targets:
          - golang-app:9000
```

Tras reiniciar Prometheus (`docker compose restart prometheus`), el estado del target puede verificarse desde su API:
```bash
curl -s localhost:9090/api/v1/targets | grep -o '"health":"[^"]*"'
```

---

## 5. Cheatsheet de comandos clave

| Objetivo | Comando |
| :--- | :--- |
| Ver headers y código HTTP de un endpoint | `curl -i localhost:9000/metrics` |
| Reconstruir y recrear un servicio en Compose | `docker compose up -d --build <servicio>` |
| Reiniciar un servicio tras editar su config | `docker compose restart prometheus` |
| Consultar estado de targets en Prometheus | `curl -s localhost:9090/api/v1/targets` |