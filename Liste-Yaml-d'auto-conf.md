Exemple vierge :
```yaml
FAI:
    adresse:
        - domaine1.fr
        - domaine2.fr
    params:
        in:
            - imap:
                host: srv.monfai.fr
                protocol: ssl
                port: 123
            - pop3:
                host: srv.monfai.fr
                protocol: starttls
                port: 123
        out:
            - auth:
                require: true
                same: true
            - smtp:
                host: srv.monfai.fr
                protocol: tls
                port: 123
        prefer:
            in: imap
            out: smtp
```
