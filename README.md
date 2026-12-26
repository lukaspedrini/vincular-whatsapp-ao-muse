# Vincular WhatsApp ao Muse — enviar mensagens a terceiros sem desconectar

*Feito por Lucas Pedrini com ajuda de IA.*

## O problema

Quem usa o Muse para ler e enviar mensagens no WhatsApp pessoal costuma cair no WhatsApp Web dentro do navegador do assistente. O problema: a guia do navegador fecha quando fica ociosa, a sessão cai, e reconectar exige digitar código de novo — várias vezes. Manter a sessão viva com verificações periódicas gasta cota e não garante nada.

Serviços hospedados de terceiros resolvem a estabilidade, mas suas conversas ficam guardadas no servidor de outra empresa, e o plano sem assinatura nas mensagens é pago.

## A solução: um servidor próprio, gratuito e local

Existe um caminho melhor: rodar um **servidor WhatsApp MCP de código aberto no próprio computador do assistente**, pareado com o seu WhatsApp como um aparelho conectado — o mesmo mecanismo do WhatsApp Web, mas sem depender de guia de navegador.

Como foi montado:

1. **Código aberto auditado.** Escolhemos um projeto MCP pessoal baseado na biblioteca Baileys, revisamos o código, fixamos uma versão conhecida e confirmamos que ele não envia dados para fora (sem telemetria).
2. **Serviço permanente local.** O servidor roda como serviço do sistema, ouvindo só em `127.0.0.1` — nenhuma porta aberta para a internet. Se a rede oscilar, ele reconecta sozinho.
3. **Pareamento único por QR code.** Você lê o QR uma vez com o celular (Aparelhos conectados → Conectar um aparelho) e pronto: não precisa digitar código de reconexão nunca mais.
4. **Dados só com você.** Sessão e histórico ficam em arquivos locais com permissão restrita. Nenhuma empresa terceira guarda suas conversas.
5. **Retenção: você decide, curta ou longa.** Esse é um dos pontos mais importantes da configuração, e a escolha é de quem usa:
   - **Curta duração (ex.: 10 ou 20 dias):** menos histórico guardado no assistente, menos exposição se um dia esse ambiente vazar. Em troca, o assistente só encontra conversa recente — o que passou do prazo é apagado da cópia local e não dá para puxar de volta sob demanda.
   - **Longa duração (ex.: 90 dias, 1 ano ou sem limite):** o assistente encontra combinados e informações antigas com facilidade. Em troca, mais histórico fica guardado, com maior exposição em caso de vazamento.
   - No celular, nada é apagado em nenhum dos casos. E mesmo com retenção longa, o WhatsApp só sincroniza o histórico recente no pareamento; conversa muito antiga pode não estar na cópia de qualquer forma. Se um dia precisar de uma conversa antiga fora da retenção, exporte pelo próprio WhatsApp e mande o arquivo (.zip) para o assistente.
   - Importante: aumentar a retenção depois só vale daí para frente. O que já foi apagado da cópia local não volta.
6. **Envio com aprovação.** O assistente só lê conversa quando você pede e só envia depois de mostrar destinatário e texto para você aprovar. Sai do seu número, como você.
7. **Proteção anti-banimento.** Limites de ritmo de envio, principalmente nos primeiros dias, para o uso parecer humano.

## Contatos pelo nome salvo

Liberando o acesso do Muse aos contatos do iPhone, o assistente passa a encontrar as pessoas pelo nome que você salvou na agenda — sem você precisar mandar o número de todo mundo.

## Riscos, sem exagero

- **Não é oficial.** A conexão usa um cliente não oficial do WhatsApp. O risco de restrição do número é baixo para uso pessoal normal (poucas mensagens, para pessoas conhecidas, sem propaganda), mas não é zero.
- **Privacidade.** Suas mensagens recentes ficam no ambiente do assistente. Retenção curta (ex.: 10 dias) reduz a exposição. Você pode desconectar quando quiser em Aparelhos conectados.
- **Histórico antigo.** O WhatsApp só sincroniza o histórico recente no pareamento. Conversa muito antiga: exporte pelo celular e envie o arquivo.

## Resultado

Conexão estável, sem reconexões manuais, sem custo mensal, sem gastar cota com verificações periódicas e sem entregar suas conversas para um serviço hospedado de terceiros.

## Prompt pronto para copiar e colar

Veja o arquivo [PROMPT.md](PROMPT.md): copie o bloco e cole no seu Muse para ele montar a mesma estrutura para você.

Palavras-chave: vincular WhatsApp ao Muse, conectar WhatsApp Muse, enviar mensagens a terceiros Muse, WhatsApp MCP, Baileys, automação WhatsApp assistente IA, WhatsApp Web desconectando.
