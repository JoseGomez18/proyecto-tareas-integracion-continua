FROM postgres:16.6-alpine
LABEL org.opencontainers.image.source="https://github.com/JoseGomez18/proyecto-tareas-integracion-continua"

COPY init.sql /docker-entrypoint-initdb.d/001-init.sql
