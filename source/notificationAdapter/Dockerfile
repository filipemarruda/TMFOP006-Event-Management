FROM python:3.12-slim

WORKDIR /src

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY notification_adapter.py .

RUN useradd --uid 10001 --create-home adapter
USER 10001

# Same build provenance the operator image carries; set by
# .github/workflows/dockerbuild-release.yml.
ARG CICD_BUILD_TIME
ARG GIT_COMMIT_SHA
ENV CICD_BUILD_TIME=$CICD_BUILD_TIME \
    GIT_COMMIT_SHA=$GIT_COMMIT_SHA

EXPOSE 8080
ENTRYPOINT ["python", "/src/notification_adapter.py"]
