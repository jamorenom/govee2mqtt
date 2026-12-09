ARG BUILD_FROM

# Build govee2mqtt from this fork's source on the Home Assistant host,
# so no GitHub Actions / GHCR image is needed.
FROM rust:1-bookworm AS govee2mqtt
ARG GOVEE_REPO=https://github.com/jamorenom/govee2mqtt
ARG GOVEE_REF=main
RUN git clone --depth 1 --branch "${GOVEE_REF}" "${GOVEE_REPO}" /src
WORKDIR /src
RUN cargo build --release --locked \
 && mkdir -p /app \
 && cp target/release/govee /app/govee \
 && cp -r assets /app/assets \
 && cp AmazonRootCA1.pem /app/

FROM $BUILD_FROM
COPY run.sh /run.sh
COPY --from=govee2mqtt /app/govee /app/
COPY --from=govee2mqtt /app/assets /app/assets/
COPY --from=govee2mqtt /app/AmazonRootCA1.pem /app/
CMD [ "/run.sh" ]
