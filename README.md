# 🏢 Sistema de Portaria - TechZone

## 📌 Descrição

Este projeto é um protótipo de um **Sistema de Portaria Inteligente** desenvolvido em **HTML, CSS e JavaScript**.

O sistema valida se um colaborador pode entrar no edifício com base em:

- ✔ Nome do colaborador
- ✔ Horário de chegada

---

## 🎯 Regras de Negócio

1. O sistema possui uma lista (Array) com os nomes dos colaboradores autorizados:
   - Ana
   - Carlos
   - Marta
   - João

2. O acesso só será permitido se:
   - O nome estiver na lista de autorizados
   - O horário for **antes das 22h**

3. Caso contrário:
   - ❌ Usuário não cadastrado
   - ❌ Fora do horário permitido (após as 22h)

---
