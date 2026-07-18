FROM dart:stable

WORKDIR /app

RUN dart pub global activate unpub

ENV PATH="$PATH:/root/.pub-cache/bin"

ADD https://github.com/ufoscout/docker-compose-wait/releases/download/2.9.0/wait /wait
RUN chmod +x /wait

COPY entrypoint.sh /app/entrypoint.sh
RUN chmod +x /app/entrypoint.sh

EXPOSE 4000

CMD ["/bin/sh", "-c", "/wait && /app/entrypoint.sh"]
