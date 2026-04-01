FROM python:3.9-alpine
RUN pip install redis celery
COPY . /app
WORKDIR /app
CMD ["sleep", "3600"]
