# casamento

Redirecionamento do QR Code. O QR aponta sempre para https://gsabin0.github.io/casamento/ e a página abre o endereço salvo em `link.json`.

## Trocar o link

Edite o valor de `destino` em `link.json` e faça o commit na `main`. A mudança entra no ar em 1 a 2 minutos.

```json
{
  "destino": "https://endereco-do-site.com.br"
}
```

- O endereço precisa começar com `http://` ou `https://`.
- Com o valor vazio, a página mostra um aviso de "em breve".
- Para testar com o site local, use o IP do computador na rede (`http://192.168.0.10:8000`), porque `localhost` no celular aponta para o próprio celular.

## Para não quebrar o QR

Não renomeie, apague ou torne privado este repositório, não desative o GitHub Pages e não troque o usuário do GitHub.
