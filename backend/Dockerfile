
# Utiliza Node.js 24 em uma imagem Debian mais enxuta
FROM node:24-bookworm-slim

# Define a pasta de trabalho dentro do container
WORKDIR /app

# Copia os arquivos de dependências
COPY package*.json ./

# Instala as dependências conforme o package-lock.json
RUN npm ci

# Copia o restante do código do backend
COPY . .

# Documenta a porta utilizada pela API
EXPOSE 3000

# Inicia o NestJS em modo de desenvolvimento
CMD ["npm", "run", "start:dev"]
