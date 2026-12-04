# Meu Controle Financeiro

React Native + Expo + TypeScript + Expo Router (Supabase a partir da Etapa 6).

## Rodar
    npm install
    npx expo install --fix   # alinha as versões ao SDK instalado
    npx expo start

## APK (Etapa 7)
    npm i -g eas-cli && eas login
    eas build -p android --profile preview

Valores monetários são sempre guardados em **centavos** (inteiros).
