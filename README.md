# ZapDesk — Central de Atendimento e Vendas (PWA) v1.1

Aplicativo para celular (Android e iPhone) e também instalável no computador (Chrome/Edge). Clientes, atendimentos, orçamentos, vendas, tarefas, respostas rápidas, **anotações** e relatórios. Não usa inteligência artificial nem servidor: é um site estático, e os dados ficam no aparelho.

## O que mudou na versão 1.1
- Removida a assistente de IA (Zia), o servidor da IA e todas as configurações ligadas a ela.
- Nova aba **Anotações**, na barra principal: título, conteúdo, categorias (Geral, Clientes, Vendas, Financeiro, Ideias, Importante), salvamento automático, data de criação e da última edição, fixar, pesquisar (ignora acentos), ordenar por edição ou criação e confirmação antes de excluir. As anotações entram no backup e na restauração.

## Arquivos
| Caminho | Para que serve |
|---|---|
| `public/index.html` | O aplicativo inteiro |
| `public/manifest.webmanifest` | Dados de instalação (nome, cores, ícones) |
| `public/service-worker.js` | Faz o app abrir sem internet |
| `public/icons/` | Ícones do aplicativo |
| `server.js` | Só para testar no computador (`npm start`) |
| `vercel.json`, `package.json` | Configurações de hospedagem |

## Colocar no ar (gratuito para testes)
A instalação como aplicativo exige um endereço **HTTPS**.
1. Suba esta pasta em um repositório do GitHub (pode ser privado).
2. Na Vercel: **Add New > Project**, importe o repositório. Não precisa de variáveis de ambiente nem de comando de build. Se pedir *Output Directory*, escreva `public`.
3. Abra o endereço gerado no celular e instale (Android: menu > Instalar app; iPhone: Compartilhar > Adicionar à Tela de Início).

Atenção: o plano gratuito (Hobby) da Vercel é só para uso pessoal e não comercial. Para uso comercial é preciso o plano Pro ou outra hospedagem estática.

## Atualizar
Altere `CACHE` em `service-worker.js` e `APP_VER` em `index.html` e publique de novo. Quem abrir o app com internet recebe a versão nova.
**Seus dados atuais continuam:** a versão 1.1 usa o mesmo armazenamento da anterior. Abra o app pelo mesmo endereço.

## Limites
- Os dados ficam no navegador de cada aparelho (sem sincronização). Limpar os dados do site apaga tudo: faça backup toda semana (Ajustes > Salvar backup).
- WhatsApp: abre conversas pelo link oficial wa.me. Não envia mensagens sozinho.
- Os avisos aparecem dentro do app; não há notificações no aparelho.
- Sem login, contas, cobrança ou sincronização.
