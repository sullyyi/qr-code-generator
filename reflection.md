# Reflection

In this assignment, I dockerized a Python QR Code Generator application.

I created a Dockerfile that installs the Python dependencies and runs the
application inside a container. The application generates QR codes from a
provided URL and saves them to the qr_codes directory.

One challenge I encountered was that my initial main.py file was empty, which
caused the container to start and immediately exit without producing logs or
output. After pulling the correct main.py from the professor's GitHub, the
container ran successfully and generated QR codes as expected.

I also learned how to mount a local directory into the container so that
generated QR code files could be accessed on the host machine. Additionally,
I verified container execution using docker logs and docker ps commands.

This repository helped reinforce how Docker packages applications and
dependencies into portable containers that can run consistently across
different environments.