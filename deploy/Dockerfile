FROM python:3.12-slim
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1 HOME=/state
RUN apt-get update && apt-get install -y --no-install-recommends ffmpeg ca-certificates && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt 'aiohttp>=3.9,<4'
COPY stagesync ./stagesync
USER 1000:1000
EXPOSE 8765
CMD ["python","-m","stagesync.cli","serve","--host","0.0.0.0","--port","8765"]
