FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y openssh-server libcap2-bin && \
    rm -rf /var/lib/apt/lists/*

RUN mkdir /var/run/sshd
RUN mkdir /etc/tmp

RUN useradd -m -s /bin/bash ctfuser && \
    echo "ctfuser:wh0isthehack3r" | chpasswd

COPY flag /etc/tmp/.flag
RUN base64 -w 0 /etc/tmp/.flag > /etc/tmp/.flag.tmp && mv /etc/tmp/.flag.tmp /etc/tmp/.flag

RUN chown root:root /etc/tmp/.flag && \
    chmod 400 /etc/tmp/.flag

RUN cp /usr/bin/tac /usr/local/bin/tac && \
    setcap cap_dac_read_search+ep /usr/bin/tac

EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]