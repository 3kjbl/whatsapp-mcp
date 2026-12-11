# Adaptação para Hermes na VPS

Esta branch preserva alterações do código da bridge e do servidor MCP usadas na integração com Hermes. Ela parte do commit `7d6a06d` do projeto original.

## Alterações principais

- Atualiza a dependência `whatsmeow` e adapta a bridge à API correspondente. A bridge requer Go 1.26 e compilação com CGO.
- Restringe a API da bridge a `127.0.0.1:18080`; o servidor Python usa o mesmo endereço.
- Redireciona mensagens de diagnóstico do módulo WhatsApp para stderr, preservando stdout para o protocolo MCP.
- Adapta os caminhos de mídia para o diretório `/opt/data/whatsapp-media` no Hermes e seu correspondente `/opt/hermes-olympus/data/whatsapp-media` no host. Esses caminhos são específicos do ambiente e devem ser adaptados antes de usar outra instalação.
- Permite fornecer `WHATSAPP_MCP_QR_PATH` para gravar temporariamente o QR de pareamento; esse arquivo concede acesso à conta e deve ser protegido e removido após o uso.

## Limites desta cópia

O código desta branch **não contém uma instalação completa do Hermes**. As unidades systemd, o socket privado, o relay, as permissões da pasta compartilhada, o ambiente Python e a skill do Hermes foram configurados separadamente na VPS e não estão neste repositório. Copiar a branch isoladamente não os recria.

Não adicione ao Git bancos SQLite, sessões de autenticação, códigos QR, mídia, conversas, segredos ou configurações privadas. A pasta `whatsapp-bridge/store/` deve permanecer fora do versionamento. A API não possui autenticação própria e deve permanecer isolada; processos locais autorizados a alcançá-la podem solicitar operações em nome da conta vinculada.

## Verificações

Em cópia temporária separada da instalação ativa, a bridge compilou, os arquivos Python alterados passaram na verificação de sintaxe e um cliente MCP inicializou e descobriu as 12 ferramentas. Esses testes não enviaram mensagens nem validaram envio de mídia real ou pareamento.
