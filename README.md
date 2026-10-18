# Qualidade 10S

Sistema de vistorias e auditorias 10S que desenvolvi para a área de qualidade da DIME Distribuidora.

Este repositório tem a **versão de demonstração**. Empresa, pessoas e setores são fictícios, e o banco de dados foi trocado por um banco simulado que roda no navegador. O sistema real roda internamente e não é público.

**Testar a demo:** https://portfolio-luizdias.vercel.app/qualidade/ (aceita qualquer e-mail e senha)

## Por que fiz

O relatório de vistoria era um documento estático. As fotos, as não conformidades, os prazos e a verificação das correções não ficavam ligados entre si, e ninguém conseguia acompanhar tudo em um lugar só.

## O que o sistema faz

- Vistoria → não conformidade → foto pelo celular → ação corretiva → verificação de eficácia, tudo dentro do sistema
- Relatório A4 gerado a partir dos registros, para imprimir ou salvar em PDF e Word
- Auditorias 10S com o checklist dos 10 sensos, plano de ação e cálculo da nota, seguindo as planilhas oficiais da empresa
- Central de alertas para prazos vencidos, não conformidades críticas e eficácia pendente
- Perfis de acesso e registro de atividades

## Situação

Em implantação. Fiz a tradução do relatório e das planilhas oficiais para o fluxo do sistema, o desenvolvimento e os ajustes.

## Tecnologias

HTML, CSS e JavaScript · Supabase (PostgreSQL, Storage, Realtime, Auth) · jsPDF · docx

## Rodar localmente

É um site estático, sem etapa de build. Basta servir a pasta:

```bash
npx serve .
```

---

Outros projetos e contato: [portfolio-luizdias.vercel.app](https://portfolio-luizdias.vercel.app)
