# Використовуємо офіційний образ node:20-alpine як базовий
FROM node:20-alpine

# Встановлюємо робочу директорію
WORKDIR /app

# Копіюємо файли залежностей
COPY package.json package-lock.json* ./

# Встановлюємо залежності
RUN npm install --production

# Копіюємо решту файлів застосунку
COPY . .

# Відкриваємо порт 3000
EXPOSE 3000

# Запускаємо від імені непривілейованого користувача node
USER node

# Команда запуску
CMD ["node", "index.js"]
