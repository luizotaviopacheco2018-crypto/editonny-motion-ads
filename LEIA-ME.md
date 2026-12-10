# editonny + motion-ads — pacote para compartilhar

Este ZIP contém as duas skills, seus scripts, referências, templates, fontes,
licenças e a biblioteca de mídia do editonny. É uma cópia portátil dos arquivos
locais, sem alterar a instalação de quem compartilhou.

- **editonny 1.1.0:** edição local de vídeos, cortes, legendas, áudio e cenas.
- **motion-ads:** roteiro, narração opcional e animação de anúncios, integrada ao
  fluxo de revisão e entrega do editonny. Esta cópia não declara versão própria.
- **Destino:** Codex ou Claude Code com terminal e acesso ao computador.
  Não é um aplicativo executável nem uma instalação automática no chat comum do
  Claude pelo navegador. Não basta anexar o ZIP para instalar os programas locais.

## Jeito mais fácil

1. Extraia o ZIP em uma pasta no seu computador.
2. Abra essa pasta no Codex ou no Claude Code.
3. Copie a mensagem de `PEDIDO-DE-INSTALACAO.txt` para uma conversa.
4. Acompanhe as permissões necessárias e a preparação das dependências.
5. Quando a instalação tiver sido verificada, inicie uma nova conversa.

O agente deve instalar as duas skills **no aplicativo em que o pedido foi feito**.
Para instalar nos dois, acrescente isso explicitamente à mensagem.

## Instruções para o agente que vai instalar

Leia integralmente `skills/editonny/SKILL.md`,
`skills/editonny/references/setup.md` e `skills/motion-ads/SKILL.md`.
Preserve os pedidos de confirmação editorial e de custos externos.

Esta distribuição contém o pacote independente de cada skill; não contém o
checkout completo do repositório nem o `install.py` oficial na raiz.
Portanto, faça o registro por cópia das pastas completas, e prepare o engine
conforme o procedimento para pacote independente. Não execute um instalador
inexistente nem substitua estes arquivos por outra versão sem consentimento.

### 1. Conferir e registrar

Inspecione os arquivos e, se possível, verifique `MANIFEST.sha256` antes da cópia.
Os caminhos do manifesto são relativos à pasta deste guia.

| Aplicativo | Pasta pessoal padrão para as duas skills |
| --- | --- |
| Codex | `~/.agents/skills/` |
| Claude Code | `~/.claude/skills/` |

`~` representa a pasta pessoal do destinatário, não a de quem enviou o ZIP.
No Windows, normalmente corresponde a `%USERPROFILE%`.
Respeite um `CLAUDE_CONFIG_DIR` personalizado, quando configurado.

Copie **as pastas completas** `skills/editonny` e `skills/motion-ads` para o
destino escolhido, de modo que os dois `SKILL.md` fiquem imediatamente dentro
das respectivas pastas. Copiar apenas os arquivos `SKILL.md` não funciona.

Antes de copiar, procure instalações existentes, inclusive por links, plugins
e diretórios legados como `~/.codex/skills`. Se houver, pare para comparar e
pergunte sobre a substituição; não sobrescreva nem crie uma cópia concorrente
silenciosamente. Preserve configurações, projetos e vídeos.

Se o usuário pedir os dois agentes, pode-se usar uma cópia compartilhada com
links de diretório, desde que suportados e verificados no sistema. Não altere
configurações gerais do Codex ou do Claude Code para registrar estas skills.

### 2. Preparar as dependências no computador de destino

Copiar a skill é apenas o registro, **não a instalação completa**.
Siga `editonny/references/setup.md` no destino instalado:

- Confirme sistema operacional, arquitetura, espaço e ferramentas existentes.
- Prepare Python compatível com o engine (>=3.10,<3.14), uv, FFmpeg/ffprobe e
  Node.js compatível (22.13+ ou 24+, conforme o contrato desta versão).
- Execute `uv sync --locked --directory <EDITONNY>/engine`, com `<EDITONNY>`
  substituído pelo caminho físico instalado. Preserve o `uv.lock`.
- Prepare o renderer fixado no template, atualmente **HyperFrames 0.8.179**,
  seu browser e o modelo padrão local de transcrição, **large-v3-turbo**,
  com o backend apropriado ao sistema. Não troque os pins por `latest`.
- Prepare o OCR local e comprove reconhecimento de texto em fixture sintética.
- Verifique diagnósticos, integridade das 79 mídias catalogadas, carregamento
  offline do modelo e render de uma composição sintética, conforme o setup.
- Execute também o diagnóstico e os testes offline do motion-ads, descritos
  em `motion-ads/references/commands.md`.
- Consulte atualizações do editonny sem instalar outra versão automaticamente.

Os caminhos `<EDITONNY>` e demais marcadores são exemplos a substituir;
não devem ser passados literalmente ao terminal.

O pacote não inclui `.venv`, `node_modules`, programas do sistema, caches do
renderer/browser, o modelo Whisper baixado nem credenciais. Esses componentes
dependem do sistema de destino e podem exigir downloads de vários GB.
Os pequenos modelos ONNX distribuídos originalmente com o engine permanecem
incluídos, com suas licenças.

Não declare tudo pronto apenas porque a skill apareceu na lista. Informe os
checks executados e qualquer download, ferramenta ou teste ainda pendente.

## Uso após a instalação

No Codex, chame `$editonny` para editar gravações ou `$motion-ads` para criar
anúncios com animação. No Claude Code, use `/editonny` ou `/motion-ads`.
Depois descreva o objetivo e indique os arquivos locais relevantes.

Narração via ElevenLabs é opcional e usa a conta/chave do destinatário, com
autorização de custos. O ZIP não fornece assinatura, créditos nem voz licenciada.
O fluxo local pode usar áudio gravado, sem esse serviço. A assinatura do agente
também não é fornecida por este pacote.

## Procedência, privacidade e limites

Pacote preparado em **09/11/2026**. Os arquivos das skills foram preservados;
foram excluídos caches, ambientes de execução, arquivos privados de ambiente
e o marcador específico da instalação de origem.
O manifesto identifica os bytes efetivamente compartilhados.

O repositório oficial do editonny foi consultado nessa data: não exibiu releases
publicadas; a página principal usa o branch `main`. A consulta de tags/histórico
não permitiu confirmar uma revisão remota exata. **Não se afirma que esta cópia
é a mais recente**, e nenhuma atualização foi aplicada para montar o ZIP.

Conferir a estrutura e integridade do ZIP não substitui os testes no computador
do destinatário. Compatibilidade completa precisa ser verificada nesse ambiente.

editonny foi criado por **Matheus Gomes** e seu código próprio é MIT.
Foram mantidos os avisos de terceiros, licenças de fontes, modelos, mídias e GSAP.
As licenças próprias de cada componente continuam aplicáveis. Não remova os
créditos nem trate todo o conteúdo como coberto por uma única licença.

Fontes:

- editonny: https://github.com/soumatheusgomes/editonny
- Pastas de instalação para Codex e Claude Code:
  https://developers.openai.com/api/reference/cli#use-the-cli-from-a-coding-agent
