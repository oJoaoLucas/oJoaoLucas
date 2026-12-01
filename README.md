## João Lucas Lima

Sistemas de Informação (FHO) · Gerente Comercial no Jura Auto Center · Araras, SP

Desenvolvo sistemas web, automações e soluções com IA aplicados a operações reais: gestão de empresas, atendimento pelo WhatsApp, visão computacional e aplicativos de uso diário.

### Tecnologias

| | |
|---|---|
| Linguagens | TypeScript, JavaScript, Python, SQL |
| Front-end | Next.js, React, Tailwind CSS, Vite |
| Back-end e dados | Node.js, Supabase, PostgreSQL, Redis |
| IA e automação | Claude API, OpenAI API, n8n, Evolution API (WhatsApp), visão computacional |
| Infraestrutura | Vercel, Cloudflare Pages, Docker (servidor próprio), Raspberry Pi, Git |

### Projetos

**Jura Auto Center — sistema de gestão**\
Sistema próprio da oficina, em uso desde novembro de 2026 no lugar do ERP antigo: ordem de serviço, orçamento, estoque, clientes, caixa e relatórios. Migração de mais de 18 mil ordens de serviço do sistema anterior, NF-e e NFS-e Nacional emitidas pelo próprio sistema, conferência automática das vendas da maquininha pela API da Rede, versão pensada pra celular e iPad, painel em tempo real na TV da oficina, servidor MCP só de leitura pra consultar o sistema com IA e mais de 750 testes automatizados.\
Next.js · TypeScript · Supabase (PostgreSQL, RLS, Realtime) · Vercel · MCP · Raspberry Pi

**Jura Auto Center — atendimento no WhatsApp (Jurinha)**\
Bot de triagem no número oficial da oficina: entende texto, áudio, foto e PDF, agrupa mensagens em sequência, coleta os dados do cliente e passa o atendimento para a equipe, sem nunca passar preço. Também manda sozinho os lembretes de retorno de manutenção, com fila renovada toda semana e regras pra proteger o número. Cada mudança é conferida contra 300 conversas reais antes de ir pro ar, e a recepção recebe alerta quando o bot para.\
Evolution API · n8n · Claude API · OpenAI API · Supabase · Redis · Docker

**Jura Auto Center — elevadores com câmera e IA**\
Lê o vídeo do DVR da oficina, identifica se cada elevador está ocupado e qual é o carro, e atualiza o sistema sozinho. Um banco de fotos local aprende com cada correção da equipe e reduz o uso da IA paga.\
Python · RTSP/ffmpeg · Claude API · DINOv2 (embeddings em GPU) · API REST no sistema de gestão

**Jura Auto Center — site** · [repositório](https://github.com/oJoaoLucas/sitejuraautocenter)\
Site institucional estático com páginas por serviço, SEO local e orçamento de pneu que abre o WhatsApp com a mensagem pronta. Troca de visual sozinho pela data: Black November, revisão de fim de ano no Natal, Ano Novo e volta das férias.\
Next.js · React · TypeScript · Tailwind CSS · Motion · Cloudflare Pages · [juraautocenter.com.br](https://juraautocenter.com.br)

<a href="https://github.com/oJoaoLucas/sitejuraautocenter"><img src="https://raw.githubusercontent.com/oJoaoLucas/sitejuraautocenter/main/docs/vitrine/black-desktop.webp" alt="Site do Jura na Black November" width="49%" /></a> <a href="https://github.com/oJoaoLucas/sitejuraautocenter"><img src="https://raw.githubusercontent.com/oJoaoLucas/sitejuraautocenter/main/docs/vitrine/natal-desktop.webp" alt="Site do Jura no Natal" width="49%" /></a>

**Aplicativo de organização da vida em casal**\
Agenda compartilhada, recados, treinos, finanças com divisão proporcional e metas, tarefas da casa, receitas e lista de mercado, viagens e listas de filmes e séries, com os módulos ligados entre si. Instalável no celular, com login por biometria, notificações push, tarefas agendadas e integração com o Home Assistant.\
React · Vite (PWA) · Node.js · Supabase (PostgreSQL com RLS, pg_cron) · WebAuthn · Web Push

**Titans Araras**\
Gestão do time de vôlei Titans Araras: atletas, chamada, mensalidades, relatórios e inscrição online, com atualização em tempo real e exportação em CSV, Excel e PDF.\
Next.js · React · TypeScript · Tailwind CSS · shadcn/ui · Supabase (Realtime) · [voleititansararas.com.br](https://voleititansararas.com.br)

**Moedin.IA**\
Assistente financeiro pessoal: gastos registrados pelo WhatsApp em texto, áudio ou foto de comprovante e acompanhados num painel web. TCC desenvolvido em equipe. · [repositório](https://github.com/oJoaoLucas/moedin-ia-vercel)\
Next.js · Supabase · n8n · Evolution API · Claude API · OpenAI API · [moedin-ia.com.br](https://moedin-ia.com.br)

### Contato

[LinkedIn](https://www.linkedin.com/in/ojoaolucas0/)\
joao.lucas.limax@gmail.com
