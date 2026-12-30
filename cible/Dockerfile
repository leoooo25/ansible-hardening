# faux serveur pour tester le rôle : ubuntu avec systemd
FROM ubuntu:24.04
RUN apt-get update \
 && apt-get install -y --no-install-recommends systemd systemd-sysv python3 openssh-server sudo \
 && rm -rf /var/lib/apt/lists/*
# systemd démarre comme sur une vraie machine
CMD ["/sbin/init"]
