# Expo Blank

Como criar um app React Native do zero com o template blank do Expo.

## Pré-requisitos

- Node.js instalado
- App **Expo Go** no celular ([Android](https://play.google.com/store/apps/details?id=host.exp.exponent) ou [iOS](https://apps.apple.com/app/expo-go/id982107779))

## Criando o projeto

```bash
npx create-expo-app@latest meu-app --template blank
cd meu-app
npx expo start
```

Leia o QR Code com o Expo Go e o app abre no celular. Também dá para apertar `a` (emulador Android), `i` (simulador iOS) ou `w` (navegador).

## Por que o template blank

Os outros templates já vêm com navegação, abas e exemplos. O **blank** traz só o essencial, o que é melhor para aprender:

| Arquivo | Para que serve |
|---|---|
| `App.js` | a tela inicial do app |
| `app.json` | nome, ícone e configurações do app |
| `index.js` | registra o componente `App` |
| `assets/` | ícone e splash screen |

## Rodando este repositório

```bash
npm install
npx expo start
```

## Exercício

Adicione um `Button` que mostra um `Alert` com o seu nome quando for tocado.
