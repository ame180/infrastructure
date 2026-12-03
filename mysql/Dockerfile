ARG MYSQL_VERSION=8.4
FROM mysql:${MYSQL_VERSION}

COPY my.cnf /etc/mysql/conf.d/my.cnf

# Dependent compose files wait on `condition: service_healthy`; the stock image defines no healthcheck.
HEALTHCHECK --interval=5s --timeout=5s --retries=3 \
  CMD mysqladmin ping -h localhost -u "${MYSQL_USER}" -p"${MYSQL_PASSWORD}" || exit 1
