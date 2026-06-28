# Sample app image — built by sample-app/compose.yml (build: ./app).
#
# arm64 ONLY (Raspberry Pi). Build on the Pi (native arm64) so this is automatic,
# or cross-build from a desktop:
#   docker buildx build --platform linux/arm64 -t sample-app ./app
# A wrong-arch image fails at runtime with `exec format error`.
#
# Replace everything below with your app. The contract with the rest of the stack
# is small:
#   - listen on <FILL:APP_PORT> (must match expose + the nginx upstream)
#   - trust the Remote-* headers the docker nginx injects; NEVER accept
#     client-supplied identity headers (the nginx authrequest snippet sets them)

FROM <FILL:BASE_IMAGE>          # arm64-capable base, e.g. python:3-slim, node:alpine

WORKDIR /app
COPY . /app

# RUN <FILL: install dependencies, e.g. pip install -r requirements.txt>

EXPOSE <FILL:APP_PORT>
# CMD <FILL: start the app, e.g. ["python", "app.py"]>
