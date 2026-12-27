# Builds one FlowGate binary. Pass its package directory from the repository root,
# for example: docker build -f deploy/docker/Dockerfile --build-arg TARGET=services/gateway .
# Both images are pinned by digest; Dependabot proposes updates (.github/dependabot.yml).
# The Go patch release matches the toolchain line of go.mod.
FROM golang:1.27.5@sha256:3e9fdd830830e9c6005d172aefd8a14aa1fd193c9975c6cb244b7810173f6d1a AS build
WORKDIR /src
COPY go.mod go.sum* ./
RUN go mod download
COPY . .
ARG TARGET
RUN test -n "$TARGET" && CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/app "./$TARGET"

FROM gcr.io/distroless/static-debian12:nonroot@sha256:afa5c872c891853ca7fcf1f12c3edb23f7eeef36189728842dd51042ff57f7ab
COPY --from=build /out/app /app
# The image already defaults to nonroot; stating it lets scanners and readers see it.
USER 65532:65532
ENTRYPOINT ["/app"]
