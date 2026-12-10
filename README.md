# editonny + motion-ads

Pacote independente para instalar as duas skills no **Codex ou Claude Code**.
Inclui instruções, scripts, templates, fontes, licenças e a biblioteca de mídia.

## Baixar

**[Baixar o pacote completo — ZIP, 493 MB](https://github.com/luizotaviopacheco2018-crypto/editonny-motion-ads/releases/latest/download/editonny-motion-ads.zip)**

[Página do download](https://github.com/luizotaviopacheco2018-crypto/editonny-motion-ads/releases/latest)
· [Guia de instalação](LEIA-ME.md)
· [Mensagem para copiar no agente](PEDIDO-DE-INSTALACAO.txt)

Use o ZIP anexado à release. O botão verde **Code → Download ZIP** baixa apenas
os guias deste repositório, não a biblioteca completa das skills.

## Instalar com ajuda do agente

Extraia o pacote, abra a pasta extraída no Codex ou Claude Code e copie a mensagem
de `PEDIDO-DE-INSTALACAO.txt` para a conversa. O agente deve ler o guia e preparar
as dependências no seu computador, respeitando as permissões necessárias.

Também é possível enviar este pedido ao agente, com acesso à rede e aos arquivos:

> Instale as skills editonny e motion-ads do pacote em
> https://github.com/luizotaviopacheco2018-crypto/editonny-motion-ads/releases/latest.
> Baixe o arquivo editonny-motion-ads.zip, confira o SHA-256 publicado e extraia
> em uma pasta de trabalho. Leia LEIA-ME.md e os SKILL.md e siga a instalação
> completa. Instale somente no aplicativo em que estamos conversando. Consulte-me
> se já houver uma instalação; não sobrescreva meus arquivos. Prepare e teste
> as dependências locais. Não atualize as skills, use serviços pagos ou envie
> meus arquivos para serviços externos sem autorização específica. Informe
> qualquer pendência e quando iniciar uma nova conversa.

Copiar as skills não conclui a preparação: Python/uv, FFmpeg, Node, renderer,
browser, transcrição local e OCR precisam ser verificados no computador de destino.
Os downloads adicionais podem ocupar vários GB. Não é um instalador para o chat
comum do Claude no navegador.

## O que está sendo compartilhado

- **editonny 1.1.0:** edição local de vídeos, cortes, legendas, áudio e cenas.
- **motion-ads:** criação de anúncios animados integrada ao fluxo do editonny.
- Snapshot preparado em **09/11/2026**, publicado aqui em **10/12/2026**.
- A cópia de motion-ads não declara número de versão próprio.
- O pacote não promete ser a versão mais recente e não foi atualizado para esta publicação.

Não inclui credenciais, assinaturas, créditos de serviços, configurações pessoais,
ambientes Python instalados, node_modules nem caches de transcrição/browser.
Narração via ElevenLabs é opcional e exige conta própria e autorização de custos.

## Integridade

Tamanho: **492.779.280 bytes**. SHA-256:

```text
e368b6c32328ea9640bfcd540162ca403be8f171cd21f29e276dfe31ddf73db2
```

O ZIP inclui `MANIFEST.sha256` com os hashes dos arquivos internos.
O pacote foi conferido antes do compartilhamento; isso não substitui os testes
de instalação e funcionamento no computador do destinatário.

## Créditos e licenças

Esta é uma **redistribuição independente**, não o repositório oficial do editonny.
O editonny foi criado por **Matheus Gomes**:
[repositório oficial](https://github.com/soumatheusgomes/editonny).

O código próprio do editonny usa MIT. Fontes, modelos, mídias, GSAP e demais
componentes mantêm suas próprias licenças e avisos, incluídos no pacote.
Não remova esses créditos nem trate todo o pacote como coberto por uma única licença.
