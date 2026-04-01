FROM python:3.9-alpine
RUN pip install flask redis
COPY . /app
WORKDIR /app
CMD ["python", "-m", "http.server", "5000"]
