# Diagnóstico de falha de resolução de nomes (DNS) no Windows

Estudo de caso em laboratório: investigação em camadas, do computador à rede externa, para identificar a origem de uma falha de acesso por nome, aplicar a correção e validar a restauração do serviço DNS.

> **Cenário simulado.** A falha foi provocada de forma controlada, em um computador próprio, por meio da configuração de um servidor DNS inválido. Após o diagnóstico, a configuração foi restaurada para obtenção automática de DNS e a resolução de nomes foi testada novamente.

## Visão geral

O objetivo deste estudo foi investigar por que um computador não conseguia acessar serviços utilizando nomes de domínio. Para isso, foram verificadas as camadas de comunicação em sequência: configuração da interface de rede, comunicação com o gateway, conectividade com a rede externa e resolução DNS.

A abordagem consistiu em testar cada camada separadamente, evitando atribuir a falha à conexão com a internet antes de verificar se o problema estava restrito à resolução de nomes.

## Descrição do problema

| Item | Descrição |
|---|---|
| Sintoma | O nome `google.com` não era resolvido |
| Comportamento observado | A conectividade por endereço IP permanecia funcional |
| Impacto | Serviços acessados por nome de domínio ficavam indisponíveis, mesmo com o link de internet ativo |
| Causa simulada | Configuração manual de um servidor DNS inválido na interface Wi-Fi |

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

Para reproduzir o cenário, o DNS IPv4 da interface Wi-Fi foi alterado para `192.0.2.1`, endereço pertencente a um bloco reservado para documentação (RFC 5737). Esse endereço foi utilizado no laboratório como servidor DNS inválido, sem expectativa de resposta às consultas.

Em seguida, o cache DNS foi limpo para evitar que registros armazenados anteriormente interferissem no teste.

```bat
netsh interface ipv4 set dnsservers name="Wi-Fi" static 192.0.2.1 validate=no
ipconfig /flushdns
```

## Investigação e diagnóstico

| Etapa | Comando | Hipótese avaliada | Resultado observado | Conclusão |
|---|---|---|---|---|
| 1. Configuração IP | `ipconfig /all` | O computador não recebeu uma configuração IP válida | IPv4 `192.168.0.109`, gateway `192.168.0.1` e DNS `192.0.2.1` | Endereçamento válido; DNS configurado incorretamente |
| 2. Gateway | `ping 192.168.0.1` | Falha de comunicação entre o computador e o roteador | 0% de perda, média de 2 ms | Comunicação com a rede local funcional |
| 3. Rede externa | `ping 8.8.8.8` | Ausência de conectividade com a internet | 0% de perda, média de 40 ms | Conectividade externa funcional |
| 4. Resolução de nomes | `nslookup google.com` | Falha no servidor DNS configurado | Tempo limite esgotado ao consultar `192.0.2.1` | Servidor DNS não responde |
| 5. Rota | `tracert google.com` | Problema no caminho até o destino | O nome de destino não foi resolvido | O traçado não pôde ser iniciado utilizando o domínio |

### Raciocínio técnico

- **`ipconfig /all`:** permite verificar endereço IPv4, máscara, gateway, DHCP e servidores DNS configurados na interface. Um endereço `169.254.x.x` (APIPA), por exemplo, poderia indicar falha na obtenção de endereço via DHCP.
- **Ping no gateway:** testa a comunicação entre o computador e o roteador, ajudando a isolar problemas da rede local.
- **Ping em um IP externo:** verifica a conectividade externa sem depender da resolução DNS.
- **`nslookup`:** consulta o servidor DNS e permite identificar qual servidor foi utilizado e se houve resposta.
- **`tracert` com nome de domínio:** depende da resolução do nome antes de iniciar o traçado. Neste cenário, a falha de resolução impediu o início do teste; isso, isoladamente, não comprova uma falha de rota.

## Identificação da causa raiz

A investigação identificou que a interface Wi-Fi estava utilizando o servidor DNS estático `192.0.2.1`, que não respondia às consultas realizadas.

Como o computador conseguia se comunicar com o gateway e alcançar um endereço IP externo, a conectividade local e externa foi preservada. A falha estava concentrada na etapa responsável por converter nomes de domínio em endereços IP.

**Causa raiz:** configuração de um servidor DNS inválido na interface Wi-Fi.

## Solução aplicada

Para corrigir a configuração, o DNS estático foi removido e a interface retornou à obtenção automática de servidores DNS por DHCP.

Comandos executados:

```bat
netsh interface ipv4 set dnsservers name="Wi-Fi" source=dhcp
ipconfig /flushdns
```

O primeiro comando configura a interface para obter os servidores DNS automaticamente por DHCP. O segundo limpa o cache de resolução do Windows, permitindo que as próximas consultas sejam realizadas novamente.

## Validação da correção

Após a aplicação da solução, foi realizado um novo teste para confirmar se o computador conseguia resolver nomes de domínio.

Comando utilizado:

```bat
ping google.com
```

### Resultado obtido

A captura de validação apresentou os seguintes resultados:

| Verificação | Resultado |
|---|---|
| Restauração do DNS automático | Comando `netsh` executado |
| Limpeza do cache DNS | Operação concluída com sucesso |
| Resolução de `google.com` | Sucesso |
| Endereço IP resolvido | `142.250.79.206` |
| Pacotes enviados | 4 |
| Pacotes recebidos | 4 |
| Pacotes perdidos | 0 (0% de perda) |
| Tempo mínimo | 38 ms |
| Tempo máximo | 41 ms |
| Tempo médio | 38 ms |

O domínio `google.com` foi convertido novamente em um endereço IPv4 e respondeu às quatro solicitações enviadas pelo comando `ping`. A ausência de perda de pacotes durante esse teste confirma que a resolução DNS voltou a funcionar e que houve resposta do destino.

**Conclusão da validação:** a correção foi bem-sucedida. Após retornar a interface à obtenção automática de DNS e limpar o cache, o Windows voltou a resolver o domínio testado.

> **Limite da evidência:** a captura demonstra o retorno funcional da resolução de nomes, mas não exibe qual endereço de servidor DNS foi efetivamente fornecido pelo DHCP. Para documentar esse detalhe, seria necessário registrar também a saída de `ipconfig /all` após a correção.

## Evidências

As imagens abaixo documentam a reprodução da falha, as etapas de diagnóstico e a validação após a correção.

### 1. Aplicação da falha e teste por IP

![Alteração do DNS, limpeza do cache e teste de conectividade por IP](screenshots/01-simulacao-dns-invalido.png)

O DNS inválido é aplicado e o teste de conectividade por endereço IP demonstra que a comunicação externa permanece funcional.

### 2. Configuração da interface Wi-Fi

![Saída do ipconfig da interface Wi-Fi com identificadores ocultados](screenshots/02-ipconfig-wifi.png)

A configuração apresenta endereçamento IPv4 válido e o servidor DNS inválido `192.0.2.1`. Os identificadores do equipamento foram ocultados.

### 3. Comunicação com o gateway

![Ping no gateway 192.168.0.1](screenshots/03-ping-gateway.png)

As quatro solicitações recebem resposta, sem perda de pacotes, indicando que a comunicação entre o computador e o roteador está operacional.

### 4. Conectividade externa

![Ping no IP externo 8.8.8.8](screenshots/04-ping-ip-externo.png)

O endereço IP externo responde às quatro solicitações, demonstrando conectividade com a rede externa sem depender de DNS.

### 5. Consulta DNS durante a falha

![nslookup com tempo limite esgotado](screenshots/05-nslookup-timeout.png)

A consulta a `google.com` é direcionada ao servidor `192.0.2.1`, mas termina por tempo limite, reforçando a identificação da falha no resolvedor DNS configurado.

### 6. Traçado de rota durante a falha

![tracert sem resolver o nome de destino](screenshots/06-tracert-falha.png)

O `tracert` não consegue resolver `google.com` e, por isso, não inicia o traçado utilizando o nome de domínio.

### 7. Restauração do DNS e validação final

![Restauração do DNS automático, limpeza do cache e ping google.com com respostas](screenshots/07-validacao-restauracao-dns.png)

Após retornar a interface à obtenção automática de DNS e limpar o cache, o teste `ping google.com` resolve o domínio para `142.250.79.206`. São recebidas quatro respostas, sem perda de pacotes, com tempo médio de 38 ms. Esta evidência registra a validação funcional da correção.

## Resultados obtidos

- A falha foi reproduzida de maneira controlada por meio da configuração de um DNS inválido.
- A comunicação com o gateway e a conectividade externa foram verificadas separadamente.
- A causa raiz foi isolada na configuração do servidor DNS da interface Wi-Fi.
- A configuração foi restaurada para obtenção automática de DNS via DHCP.
- O cache DNS foi limpo após a correção.
- A resolução de `google.com` foi validada com sucesso, com quatro respostas e 0% de perda de pacotes.

## Aprendizados técnicos

- Conectividade por IP e resolução de nomes são etapas diferentes e devem ser testadas separadamente.
- A investigação em camadas reduz hipóteses e evita intervenções desnecessárias no roteador ou em outros componentes da rede.
- O `nslookup` ajuda a identificar diretamente o servidor DNS utilizado e o comportamento da consulta.
- A falha de um comando deve ser interpretada considerando suas dependências: neste caso, o `tracert` não iniciou porque o nome não foi resolvido.
- A validação após a correção é indispensável para demonstrar que o procedimento resolveu o problema, e não apenas alterou uma configuração.

**Competências demonstradas:** diagnóstico de rede em Windows, análise de configuração IPv4, DHCP, DNS, utilização de ferramentas de linha de comando, identificação de causa raiz, aplicação de procedimento corretivo, validação técnica e documentação de evidências.

## Conclusão

O estudo demonstrou, na prática, como uma configuração DNS incorreta pode impedir o acesso a serviços por nome de domínio mesmo quando a conectividade IP permanece funcional.

A investigação em camadas permitiu identificar a causa raiz sem realizar alterações desnecessárias no roteador ou na infraestrutura de rede. Após restaurar a obtenção automática de DNS e limpar o cache, o teste com `ping google.com` confirmou o retorno da resolução de nomes, com quatro respostas e nenhuma perda de pacotes.

Com a etapa de validação registrada, o ciclo de diagnóstico, correção e verificação foi concluído.
