```dockerfile
FROM public.ecr.aws/amazonlinux/amazonlinux:2023-minimal AS builder
WORKDIR /app

RUN dnf install -y gcc libpq-devel python3-devel \
    && dnf clean all

COPY requirements.txt .
RUN pip install --no-cache-dir --ignore-installed setuptools -r requirements.txt \
    && python3 -m venv /opt/venv

FROM public.ecr.aws/amazonlinux/amazonlinux:2023-minimal
WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
RUN dnf install -y curl-minimal

COPY ./src /app/src/

EXPOSE 3000
ENV PATH="$PATH:/opt/venv/bin"
CMD ["python", "-m", "http.server", "3000", "--bind", "127.0.0.1"]
```