Exemple vierge :
```yaml
FAI:
    adresse:
        - domaine1.fr
        - domaine2.fr
    params:
        in:
            p_name:
                type: imap / pop3
                host: srv.monfai.fr
                protocol: ssl / tls / starttls / none
                port: 123
            - p_name_2:
                [...]
        out:
            - smtp:
                type: smtp
                host: srv.monfai.fr
                protocol: tls
                port: ssl / tls / starttls / none
                require_auth: true
                # implicit >> auth_diff: false
            - smtp_auth:
                [...]
                # si authentification avec login différent
                auth_diff: true
        prefer:
            in: p_name
            out: smtp
```
