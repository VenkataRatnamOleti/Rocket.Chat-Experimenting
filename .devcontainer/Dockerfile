FROM ://microsoft.com

RUN apt-get update && apt-get install -y \
    apt-transport-https \
    build-essential \
    ca-certificates \
    curl \
    git \
    jq \
    libssl-dev \
    python3 \
    unzip && \
    rm -rf /var/lib/apt/lists/*

# Switch to the non-root 'vscode' user so nvm and ~/.meteor install in the right home directory
USER vscode
WORKDIR /home/vscode

# Install nvm and Node.js 22.22.3 + Yarn
ENV NVM_DIR="/home/vscode/.nvm"
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.6/install.sh | bash && \
    bash -c ". $NVM_DIR/nvm.sh && nvm install 22.22.3 && nvm alias default 22.22.3 && npm install -g yarn"

# Install the exact Meteor 3.5.2 version required by Rocket.Chat
RUN curl "https://meteor.com" | sh

ENV PATH="/home/vscode/.meteor:/home/vscode/.nvm/versions/node/v22.22.3/bin:$PATH"
