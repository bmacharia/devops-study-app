FROM python:3.13-alpine@sha256:8451adc2cf05f2fb0c76ef80e3a9f9b6866b1d20137f6d39e9dc955c41cb7f56 AS builder
COPY --from=ghcr.io/astral-sh/uv@sha256:8378047194bd6f361220fb1a9af9cebb3f348ae967f2c7d5997d47fc3dd64fe9 /uv /uvx /bin/

# Change the working directory to the `app` directory
WORKDIR /app

# Install dependencies in a cache layer. This speeds up build time
RUN --mount=type=cache,target=/root/.cache/uv \
  --mount=type=bind,source=uv.lock,target=uv.lock \
  --mount=type=bind,source=pyproject.toml,target=pyproject.toml \
  uv sync --locked --no-dev --no-install-project --no-editable

# Copy the project into the intermediate image
COPY . /app

# Sync the project and install it, now that we have access to the source code
RUN --mount=type=cache,target=/root/.cache/uv \
  uv sync --locked --no-dev --no-editable

FROM python:3.13-alpine@sha256:8451adc2cf05f2fb0c76ef80e3a9f9b6866b1d20137f6d39e9dc955c41cb7f56

# Apply available operating system security updates
RUN apk upgrade --no-cache

# Remove package-management tooling from the runtime image.
RUN python -m pip uninstall --yes pip \
  && python -c "import importlib.util; assert importlib.util.find_spec('pip') is None"

# Create a non-root user and group with specific IDs
RUN addgroup -S -g 1000 app && adduser -S -u 1000 -G app app

# Copy the environment from builder
COPY --from=builder --chown=root:root /app/.venv /app/.venv

# Switch to the non-root user
USER app

# Expose the correct port
EXPOSE 22111

# Run Flask through Gunicorn using threaded workers.
CMD ["/app/.venv/bin/gunicorn", \
     "--bind", "0.0.0.0:22111", \
     "--workers", "2", \
     "--worker-class", "gthread", \
     "--threads", "4", \
     "--access-logfile", "-", \
     "frontend.main:app"]

