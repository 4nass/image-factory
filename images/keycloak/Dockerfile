FROM quay.io/keycloak/keycloak:26.6.3 AS builder

WORKDIR /opt/keycloak
ADD --chown=keycloak:keycloak --chmod=644 config/keycloak.conf /opt/keycloak/conf/keycloak.conf
ADD --chown=keycloak:keycloak --chmod=644 config/extensions/*.jar /opt/keycloak/providers/
RUN /opt/keycloak/bin/kc.sh build

FROM quay.io/keycloak/keycloak:26.6.3

COPY --from=builder /opt/keycloak/ /opt/keycloak/

ENTRYPOINT ["/opt/keycloak/bin/kc.sh"]