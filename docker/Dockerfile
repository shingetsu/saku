FROM python:3.15.2-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e

RUN groupadd -g 1000 saku && \
    useradd -m -d /saku -s /bin/bash -u 1000 -g 1000 saku

WORKDIR /saku
ENV PATH=/saku/.local/bin:$PATH

USER saku:saku
COPY Pipfile* ./
RUN python -m pip install pipenv && \
    pipenv install && \
    rm -Rf .cache

USER root:root
COPY docker/entrypoint.sh /
RUN chmod 755 /entrypoint.sh && \
  chown -R root:root /saku && \
  chmod 755 /saku
COPY file file
COPY shingetsu shingetsu
COPY template template
COPY www www
COPY saku.py .
COPY docker/saku.ini file
RUN python -m compileall shingetsu

EXPOSE 8000
ENTRYPOINT ["/entrypoint.sh"]
