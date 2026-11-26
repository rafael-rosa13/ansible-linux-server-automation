FROM ubuntu:24.04

RUN apt-get update && apt-get install -y openssh-server sudo python3 && \
    mkdir /var/run/sshd && \
    useradd -m -s /bin/bash ansible && \
    echo 'ansible:ansible123' | chpasswd && \
    adduser ansible sudo && \
    echo 'ansible ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers

EXPOSE 22 80

CMD ["/usr/sbin/sshd", "-D"]
