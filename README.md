# Personal Counter

Aplicação web para treinos com contador regressivo e narração por voz.

## Como usar

1. Abra o arquivo `index.html` no navegador
2. Cole seu CSV no formato `nome do exercício,segundos` (um por linha)
3. Clique em **Iniciar Treino**

## Funcionalidades

- Contagem regressiva com exibição em destaque
- Narração do nome do exercício via Speech Synthesis API
- Contagem em voz alta nos múltiplos de 10 e nos últimos 3 segundos
- CSV salvo automaticamente no LocalStorage
- Avanço automático entre exercícios

## Exemplo de CSV

```
Agachamento,30
Flexão,20
Abdominal,40
Prancha,30
```
