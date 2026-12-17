# Comandos Básicos de Rede no CMD (N1)

Anotações rápidas para triagem inicial de conectividade no Windows.

* `ipconfig` — verifica se a máquina recebeu um endereço IP válido e qual é o Gateway Padrão da rede.
* `ping 8.8.8.8` — testa se o computador consegue alcançar a internet (se há resposta, a conexão externa está ativa).
* `ipconfig /flushdns` — limpa o cache de DNS quando um endereço/site específico não carrega ou apresenta comportamento estranho.
* `ipconfig /release` e `ipconfig /renew` — libera e solicita um novo IP na rede quando há falha de atribuição ou travamento simples.
* * `ipconfig /all` — exibe detalhes completos da rede, como endereço MAC, servidor DHCP e DNS configurados.
* `tracert 8.8.8.8` — mostra o caminho da conexão até o destino para identificar onde há lentidão ou bloqueio.
* `nslookup google.com` — testa se o DNS está conseguindo traduzir o nome do site para um endereço IP.
