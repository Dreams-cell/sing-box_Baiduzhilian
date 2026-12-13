
{
  "log": {
    "disabled": true
  },
  "dns": {
    "servers": [
      {
        "type": "hosts",
        "tag": "hosts",
        "predefined": {
          "dns.alidns.com": [
            "223.5.5.5",
            "223.6.6.6",
            "2400:3200::1",
            "2400:3200:baba::1"
          ],
          "dns.sse.cisco.com": [
            "208.67.220.220",
            "208.67.222.222",
            "2620:119:35::35",
            "2620:119:53::53"
          ],
          "dns.umbrella.com": [
            "208.67.220.220",
            "208.67.222.222",
            "2620:119:35::35",
            "2620:119:53::53"
          ],
          "one.one.one.one": [
            "1.1.1.1",
            "1.0.0.1",
            "2606:4700:4700::1111",
            "2606:4700:4700::1001"
          ],
          "1dot1dot1dot1.cloudflare-dns.com": [
            "1.1.1.1",
            "1.0.0.1",
            "2606:4700:4700::1111",
            "2606:4700:4700::1001"
          ],
          "dns.cloudflare.com": [
            "162.159.61.8",
            "172.64.41.8",
            "2a06:98c1:52::8",
            "2803:f800:53::8"
          ],
          "cloudflare-dns.com": [
            "104.16.248.249",
            "104.16.249.249",
            "2606:4700::6810:f8f9",
            "2606:4700::6810:f9f9"
          ],
          "engage.cloudflareclient.com": [
            "162.159.192.1",
            "2606:4700:d0::a29f:c001"
          ],
          "doh.pub": [
            "1.12.12.12",
            "120.53.53.53"
          ],
          "dot.pub": [
            "1.12.12.12",
            "120.53.53.53"
          ],
          "dns.google": [
            "8.8.8.8",
            "8.8.4.4",
            "2001:4860:4860::8888",
            "2001:4860:4860::8844"
          ],
          "dns.quad9.net": [
            "9.9.9.9",
            "149.112.112.112",
            "2620:fe::fe",
            "2620:fe::9"
          ],
          "dns.sb": [
            "45.11.45.11",
            "185.222.222.222",
            "2a09::",
            "2a11::"
          ],
          "common.dot.dns.yandex.net": [
            "77.88.8.8",
            "77.88.8.1",
            "2a02:6b8::feed:0ff",
            "2a02:6b8:0:1::feed:0ff"
          ]
        }
      },
      {
        "type": "local",
        "tag": "dns-local"
      },
      {
        "type": "fakeip",
        "tag": "dns-fakeip",
        "inet4_range": "198.18.0.0/15",
        "inet6_range": "fc00::/18"
      }
    ],
    "rules": [
      {
        "preferred_by": [
          "hosts"
        ],
        "action": "route",
        "server": "hosts"
      },
      {
        "rule_set": [
          "geosite-category-ads-all"
        ],
        "action": "reject"
      },
      {
        "inbound": [
          "tun-in"
        ],
        "action": "route",
        "server": "dns-fakeip"
      }
    ],
    "final": "dns-local",
    "strategy": "ipv4_only"
  },
  "inbounds": [
    {
      "type": "tun",
      "tag": "tun-in",
      "address": [
        "172.19.0.1/30",
        "fdfe:dcba:9876::1/126"
      ],
      "mtu": 9000,
      "auto_route": true,
      "strict_route": true
    },
    {
      "type": "mixed",
      "tag": "mixed-in",
      "listen": "0.0.0.0",
      "listen_port": 10808
    }
  ],
  "outbounds": [
    {
"type": "http",
  "tag": "proxy",
  "server": "cloudnproxy.n.shifen.com",
  "server_port": 443,
  "path": "",
  "headers": {
    "Host": "pushbos.baidu.com",
    "Proxy-Connection": "Keep-Alive",
    "Connection": "keep-alive",
    "X-T5-Auth": "1109293052",
    "User-Agent": "Mozilla/5.0 (Linux; Android 12) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/104.0.0.0 Mobile Safari/537.36 baiduboxapp/8.2.5",
    "X-Bd-Traceid": "0000000000000000000000000000000000000000",
    "X-Bd-Product": "BDUSS",
    "X-Bd-Uid": "0",
    "X-Bd-Client-Type": "UDP-TRANS",
    "X-Bd-Trans-Type": "masquerade",
    "X-Bd-Request-Mode": "tunnel",
    "X-TLS-Version": "TLSv1.3",
    "Accept": "*/*",
    "Content-Length": "0"
  },
  "domain_resolver": "dns-local"
  },
    {
      "type": "direct",
      "tag": "direct"
    },
    {
      "type": "block",
      "tag": "block"
    }
  ],
  "route": {
    "rule_set": [
      {
        "type": "remote",
        "tag": "geosite-category-ads-all",
        "format": "binary",
        "url": "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-category-ads-all.srs",
        "update_interval": "24h",
        "http_client": "rule-set-client"
      }
    ],
    "rules": [
      {
        "action": "sniff",
        "sniffer": [
          "http",
          "tls",
          "quic"
        ]
      },
      {
        "protocol": [
          "dns"
        ],
        "action": "hijack-dns"
      },
      {
        "rule_set": [
          "geosite-category-ads-all"
        ],
        "action": "reject"
      }
    ],
    "final": "proxy",
    "auto_detect_interface": true,
    "default_domain_resolver": "dns-local",
    "default_http_client": "rule-set-client