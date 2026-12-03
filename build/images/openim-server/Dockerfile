FROM golang:alpine AS builder

ENV SERVER_DIR=/openim-server
WORKDIR $SERVER_DIR

COPY protocol/go.mod /protocol/go.mod
COPY open-im-server/go.mod open-im-server/go.sum ./
RUN go mod download

COPY protocol/ /protocol/
COPY open-im-server/ ./

ARG CMD_PATH
ARG BINARY_NAME
ARG RELEASE=false

RUN --mount=type=cache,target=/root/.cache/go-build if [ "$RELEASE" = "true" ]; then \
    go build -trimpath -ldflags "-s -w" -o _output/${BINARY_NAME} ./${CMD_PATH}; \
    else \
    go build -o _output/${BINARY_NAME} ./${CMD_PATH}; \
    fi

FROM alpine:latest

RUN apk add --no-cache bash

ARG BINARY_NAME
ENV BINARY_NAME=${BINARY_NAME}
ENV SERVER_DIR=/openim-server
WORKDIR $SERVER_DIR

COPY --from=builder $SERVER_DIR/_output/${BINARY_NAME} ./_output/${BINARY_NAME}

ENTRYPOINT ["sh", "-c", "_output/${BINARY_NAME}"]
