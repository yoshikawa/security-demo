# ---- build ----
FROM golang:1.27-trixie AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
# modernc.org/sqlite は pure Go なので cgo 不要
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /sysken .

# ---- run ----
FROM debian:trixie-slim
# ping コマンド（OSコマンドインジェクションのデモ用）
RUN apt update \
 && apt install -y --no-install-recommends iputils-ping \
 && rm -rf /var/lib/apt/lists/*
COPY --from=build /sysken /usr/local/bin/sysken

# 攻撃が成功しても被害を最小化するため、root ではなく一般ユーザーで動かす
RUN useradd --create-home sysken
USER sysken
WORKDIR /home/sysken

EXPOSE 8080
CMD ["sysken"]
