FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y openssh-client openssh-server && \
    apt-get clean && \
    mkdir /var/run/sshd

# Crear usuario prueba con contraseña prueba
RUN useradd -m -s /bin/bash prueba && \
    echo "prueba:prueba" | chpasswd

RUN sed -i 's/#PasswordAuthentication yes/PasswordAuthentication yes/' /etc/ssh/sshd_config

EXPOSE 22

CMD ["/usr/sbin/sshd", "-D"]