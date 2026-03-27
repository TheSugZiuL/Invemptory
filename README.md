# This is my new App :)

### 1. Objetivo do produto

Construir um aplicativo desktop acessível para pequenas e médias empresas, focado em:

- organização física do estoque;

- endereçamento de itens por localização;

- inventário assistido;

- movimentações com rastreabilidade;

- operações offline-first;

- sincronização com cloud;

- atualização automática do cliente desktop;

- base pronta para expansão futura com scanner, câmera, voz e busca por imagem.

### 2. Diretrizes de arquitetura

#### Princípios obrigatórios

1. **Offline-first:** o desktop precisa continuar útil sem internet.

2. **Fonte operacional local:** o usuário trabalha sobre SQLite local.

3. **Sync por eventos,** não por espelhamento bruto de tabelas.

4. **App rápido e estável:** nenhuma operação pesada deve travar a interface.

5. **Cloud para consolidação:** nuvem concentra autenticação, auditoria, backup lógico, relatórios agregados e múltiplos dispositivos.


## Premissas do MVP

- uma empresa pode ter um ou mais depósitos;

- cada item pode possuir um ou mais códigos de barra;

- cada item pode estar em uma ou mais localizações;

- todas as movimentações precisam gerar histórico;

- o inventário precisa registrar contagem física e divergência;

- o blueprint do estoque é a camada visual de apoio.