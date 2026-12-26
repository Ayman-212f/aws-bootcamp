FROM python:3.10-slim-buster

# container filesystem not the /backend-flask localhost
# create a new folder /backend-flask inside the container
WORKDIR /backend-flask

# copy this file from localhost to the container
# it contains the libraries want to install to run the app
COPY requirements.txt requirements.txt

# inside the container install the python libraries used for the app
RUN pip3 install -r requirements.txt

# copy everything (first dot .) from the localhost to the container (second dot .)
COPY . .

# set enviroment variables (Env Vars)
ENV FLASK_ENV=development

EXPOSE ${PORT}
CMD [ "python3", "-m" , "flask", "run", "--host=0.0.0.0", "--port=4567"]