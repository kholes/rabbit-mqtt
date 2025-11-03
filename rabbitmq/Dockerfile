FROM rabbitmq:3.13-management-alpine

COPY ./rabbitmq.conf /etc/rabbitmq/rabbitmq.conf
COPY ./definitions.json /etc/rabbitmq/definitions.json
COPY ./enabled_plugins /etc/rabbitmq/enabled_plugins

EXPOSE 15672
RUN chmod 777 -R /etc/rabbitmq