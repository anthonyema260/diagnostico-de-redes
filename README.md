# Diagnóstico de falha de resolução de nomes (DNS) no Windows

Estudo de caso em laboratório: investigação em camadas, do computador à rede externa, para isolar a origem de uma falha de acesso por nome.

> **Cenário simulado.** A falha foi provocada de forma controlada, em um computador próprio, por meio da configuração de um servidor DNS inválido.

## Visão geral

O objetivo foi responder à pergunta "por que o computador não está acessando a internet?", verificando cada ponto do caminho: interface de rede, roteador, rede externa e DNS. Cada teste serve para confirmar ou descartar uma camada antes de avançar para a próxima.

## Descrição do problema

| Item | Descrição |
|---|---|
| Sintoma | O nome `google.com` não é resolvido |
| Comportamento observado | A conectividade por endereço IP permanece funcional |
| Impacto esperado | Serviços acessados por nome de domínio ficam indisponíveis para o usuário, mesmo com o link ativo |

## Ambiente e tecnologias envolvidas

| Item | Detalhe |
|---|---|
| Sistema operacional | Windows |
| Terminal | Prompt de Comando (Administrador) |
| Interface analisada | Wi-Fi (MediaTek Wi-Fi 6 MT7921) |
| Endereço IPv4 | `192.168.0.109/24`, com DHCP habilitado |
| Gateway padrão | `192.168.0.1` |
| Ferramentas | `netsh`, `ipconfig`, `ping`, `nslookup`, `tracert` |

## Simulação da falha

O DNS IPv4 da interface Wi-Fi foi alterado para `192.0.2.1`, endereço de um bloco reservado para documentação (RFC 5737), que não deve responder a consultas. Em seguida, o cache DNS foi limpo para evitar que respostas armazenadas mascarassem a falha.

```bat
netsh interface ipv4 set dnsservers name="Wi-Fi" static 192.0.2.1 validate=no
ipconfig /flushdns
```

## Investigação e diagnóstico

| Etapa | Comando | Hipótese avaliada | Resultado | Conclusão |
|---|---|---|---|---|
| 1. Configuração IP | `ipconfig /all` | O PC não recebeu um endereço válido | IPv4 `192.168.0.109`, gateway `192.168.0.1`, DNS `192.0.2.1` | Endereçamento válido; DNS divergente |
| 2. Gateway | `ping 192.168.0.1` | Falha entre o PC e o roteador | 0% de perda, média de 2 ms | Rede local funcional |
| 3. Rede externa | `ping 8.8.8.8` | Falta de saída para a internet | 0% de perda, média de 40 ms | Conectividade externa funcional |
| 4. Resolução de nomes | `nslookup google.com` | Falha no DNS | Tempo limite esgotado no servidor `192.0.2.1` | Servidor DNS não responde |
| 5. Rota | `tracert google.com` | Falha em algum ponto do caminho | Nome de destino não resolvido | A rota não chega a ser traçada sem resolução de nome |

### Raciocínio técnico

- **`ipconfig /all`:** mostra o endereço, o gateway e o servidor DNS em uso. Um endereço `169.254.x.x` (APIPA) indicaria falha na obtenção de IP via DHCP.
- **Ping no gateway:** testa o trecho local antes de atribuir o problema ao provedor.
- **Ping em um IP externo:** verifica a saída para a internet sem depender de DNS.
- **`nslookup`:** consulta o servidor DNS diretamente e informa qual servidor foi usado.
- **`tracert` com nome de domínio:** depende da resolução do nome antes de enviar os pacotes. A falha reforça o diagnóstico, mas não indica em qual salto haveria perda.

## Identificação da causa raiz

A interface Wi-Fi estava configurada com o servidor DNS estático `192.0.2.1`, que não responde. Sem um resolvedor funcional, o sistema não converte nomes de domínio em endereços IP.

O PC, o roteador e a saída para a internet foram descartados como causa pelos testes das etapas 1 a 3.

## Solução

Procedimento para devolver a interface à obtenção automática de DNS:

```bat
netsh interface ipv4 set dnsservers name="Wi-Fi" source=dhcp
ipconfig /flushdns
```

O primeiro comando remove o servidor estático e volta a usar o DNS entregue pelo DHCP. O segundo descarta o cache de resolução.

## Validação

> **Pendente:** a evidência da restauração ainda não foi registrada.

Teste de validação previsto:

```bat
ping google.com
```

Critério de sucesso: o nome é resolvido para um endereço IP e há resposta aos pacotes.

## Evidências

### 1. Aplicação da falha e teste por IP

![Alteração do DNS, limpeza do cache e ping em 8.8.8.8](screenshots/01-simulacao-dns-invalido.png)

O DNS inválido é aplicado e o `ping 8.8.8.8` segue respondendo sem perda.

### 2. Configuração da interface Wi-Fi

![Saída do ipconfig da interface Wi-Fi com identificadores ocultados](screenshots/02-ipconfig-wifi.png)

Endereçamento válido e servidor DNS `192.0.2.1`. Os identificadores do equipamento foram ocultados.

### 3. Comunicação com o gateway

![Ping no gateway 192.168.0.1](screenshots/03-ping-gateway.png)

Quatro respostas, sem perda: o trecho entre PC e roteador está operacional.

### 4. Conectividade externa

![Ping no IP externo 8.8.8.8](screenshots/04-ping-ip-externo.png)

Quatro respostas, sem perda: há saída para a internet.

### 5. Consulta DNS

![nslookup com tempo limite esgotado](screenshots/05-nslookup-timeout.png)

A consulta é direcionada a `192.0.2.1` e expira.

### 6. Traçado de rota

![tracert sem resolver o nome de destino](screenshots/06-tracert-falha.png)

O `tracert` não consegue resolver `google.com` e não inicia o traçado.

## Resultados obtidos

- A falha foi isolada na resolução de nomes.
- Rede local e conectividade externa foram descartadas com evidências.
- O procedimento de correção foi definido; sua validação está pendente.

## Aprendizados técnicos

- Conectividade por IP e resolução de nomes devem ser testadas separadamente.
- Diagnosticar do ponto mais próximo ao mais distante reduz o número de hipóteses.
- A mensagem de erro de uma ferramenta precisa ser interpretada: a falha do `tracert` neste caso não era um problema de rota.

**Competências demonstradas:** diagnóstico de rede em Windows, leitura de configuração IP, análise de DNS, documentação técnica e cuidado com dados sensíveis em evidências.

## Conclusão

A investigação em camadas permitiu localizar a falha no servidor DNS configurado, sem alterar roteador ou equipamento. O estudo será encerrado com o registro do teste de validação após a restauração.
