FROM alpine
ARG TARGETARCH
RUN apk add --no-cache curl jq && \
curl -LO https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/${TARGETARCH}/kubectl && \
chmod u+x kubectl && mv kubectl /bin/kubectl

CMD ["/bin/kubectl","get","pods"]
