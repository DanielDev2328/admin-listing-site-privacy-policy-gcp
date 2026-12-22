# 🔐 Política de Privacidade — Cookie Watcher Admin Listings

Este repositório guarda a **página de política de privacidade** da extensão do Chrome **Cookie Watcher Admin Listings**. A página é publicada automaticamente pelo **GitHub Pages** e o link dela é exigido na publicação da extensão na Chrome Web Store.

---

## 📄 O que tem aqui

| Arquivo | Para que serve |
| --- | --- |
| `index.html` | A política de privacidade, em português e inglês |
| `.github/workflows/pages.yml` | Workflow que publica o `index.html` no GitHub Pages |
| `README.md` | Este arquivo |

---

## 🧩 Sobre a extensão

A extensão lê os cookies de sessão `SPC_SEC_SI` e `SSO_C` do `admin.listing.shopee.com` e envia para a API do **bot-listing-admin**, junto com o e-mail do usuário. A política descreve exatamente isso: o que é coletado, para que serve, com quem é compartilhado e por quanto tempo fica guardado.

> Se a extensão mudar (novos dados, novos sites, novos destinos), **atualize a política antes de publicar a nova versão**.

---

## 🚀 Como publicar

Pré-requisito (feito uma vez): em **Settings > Pages**, em **Build and deployment**, escolha **Source: GitHub Actions**.

1. Edite o `index.html`.
2. Faça o commit e o push para a `main`.
3. O workflow **Deploy GitHub Pages** roda sozinho e publica a página.

Acompanhe o deploy na aba **Actions**. A URL publicada aparece no próprio job e em **Settings > Pages**.

Você também pode rodar o deploy manualmente pela aba **Actions**, em **Deploy GitHub Pages > Run workflow**.

---

## ✏️ Como atualizar

- Mantenha as duas versões, **português e inglês**, sempre iguais em conteúdo.
- Atualize a data de **"Última atualização"** no topo da página a cada mudança.
- Não use dados de contato de terceiros; o contato precisa ser de quem responde por privacidade.

---

## 📬 Contato

Dúvidas sobre privacidade: **daniel.sbatista@shopee.com**
