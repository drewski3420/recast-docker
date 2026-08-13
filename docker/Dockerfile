FROM python:3.10-slim-bullseye

WORKDIR /app

RUN mkdir log

#Install dependencies
COPY requirements.txt .

RUN apt update && apt install curl -y
RUN pip install --upgrade pip
RUN pip3 install -r requirements.txt

COPY . .

##Run it
ENTRYPOINT ["python", "manage.py", "runserver", "0.0.0.0:8000"]
