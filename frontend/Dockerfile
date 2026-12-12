
# Utiliza Node.js 24 em uma imagem Debian enxuta
FROM node:24-bookworm-slim

# Define a pasta de trabalho dentro do container
WORKDIR /app

# Copia os arquivos de dependências
COPY package*.json ./

# Instala as dependências conforme o package-lock.json
RUN npm ci

# Copia o restante do código do frontend
COPY . .

# Documenta a porta utilizada pelo Vite
EXPOSE 5173

# Inicia o servidor Vite permitindo conexões externas
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
