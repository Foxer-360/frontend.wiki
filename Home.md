Welcome to the frontend wiki!

This is just example of Dockerfile for kohinoor with ssh.
```
FROM node:11.10.1

# Prepare Git LFS
WORKDIR /usr/git-lfs

ADD https://github.com/git-lfs/git-lfs/releases/download/v2.7.1/git-lfs-linux-amd64-v2.7.1.tar.gz .
RUN tar -xf ./git-lfs-linux-amd64-v2.7.1.tar.gz
RUN ln -s /usr/git-lfs/git-lfs /bin/git-lfs

# Authorize SSH Host
RUN mkdir -p /root/.ssh && \
    chmod 0700 /root/.ssh && \
    ssh-keyscan github.com > /root/.ssh/known_hosts

COPY github-key /root/.ssh/id_rsa
COPY github-key.pub /root/.ssh/id_rsa.pub
RUN chmod 600 /root/.ssh/id_rsa && \
    chmod 600 /root/.ssh/id_rsa.pub

# Setup Frontend
WORKDIR /usr/src/frontend

COPY package.json .
COPY yarn.lock .

RUN yarn

COPY . .
RUN yarn deps

RUN rm -rf components/kohinoor/node_modules/@types

# Build React App
RUN yarn build

# Build Server
RUN yarn buildServer

EXPOSE 3001

CMD ["yarn", "start"]
CMD ["yarn", "server"]

```
