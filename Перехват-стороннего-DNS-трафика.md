При использовании DNS-шифрования (dnscrypt-proxy, [https-dns-proxy](https://github.com/gSpotx2f/ruantiblock_wiki_v0.9/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-https%E2%80%91dns%E2%80%91proxy) и пр.), а также в режимах обхода блокировок `*-fqdn`, необходимо чтобы все хосты в локальной сети всегда использовали DNS-сервер роутера для разрешения DNS-запросов. Некоторые мобильные устройства могут делать DNS-запросы в обход роутера, даже при наличии корректной конфигурации (например, Android устройства могут обращаться к DNS-серверам Google). Решить проблему можно принудительным перенаправлением всего локального DNS-трафика на DNS-сервер роутера. Следующие команды добавят правило `dnsproxy-dns-leaks` в конфигурацию межсетевого экрана:

    uci add firewall redirect
    uci set firewall.@redirect[-1].src="lan"
    uci set firewall.@redirect[-1].src_dport="53"
    uci set firewall.@redirect[-1].target="DNAT"
    uci set firewall.@redirect[-1].dest_ip="`uci get network.lan.ipaddr|sed 's-/.*$--'`"
    uci set firewall.@redirect[-1].name="dnsproxy-dns-leaks"
    uci commit firewall
