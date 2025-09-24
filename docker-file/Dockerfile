 FROM ubuntu:latest

WORKDIR /app

COPY . /app

RUN apt-get update && apt-get install -y python3 pyhton3-pip


ENV NAME World

CMD ["pyhton3", "app.py"]
  
