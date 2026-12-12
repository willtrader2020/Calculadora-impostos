# Calculadora de Impostos — versão PWA (pronta para gerar o APK)

Compara nanoempreendedor, MEI, pessoa física com CNPJ técnico e Simples
Nacional para várias profissões, mostrando CABE/NÃO CABE e o custo por mês
e por ano. É um PWA: instala como app e funciona offline depois da primeira
abertura.

## Arquivos deste ZIP

- `index.html` — a calculadora (já ligada ao manifest e ao service worker)
- `manifest.json` — nome, cores e ícones do app
- `sw.js` — service worker (cache offline)
- `icon-192.png` e `icon-512.png` — ícones do app
- `README.md` — este passo a passo

## 1. Subir no GitHub (mesmo repositório)

1. Descompacte o ZIP.
2. Abra o repositório **Calculadora-impostos** no GitHub.
3. Toque em **Add file → Upload files** e escolha os 5 arquivos:
   `index.html`, `manifest.json`, `sw.js`, `icon-192.png` e `icon-512.png`.
   Todos na **raiz** do repositório, sem pasta. O `index.html` novo substitui o atual.
4. Toque em **Commit changes** para confirmar.

## 2. Conferir o GitHub Pages

1. Em **Settings → Pages**, confirme **Deploy from a branch**, branch `main`,
   pasta `/(root)`, e salve se precisar.
2. Espere 1–2 minutos e abra o link publicado:
   https://willtrader2020.github.io/Calculadora-impostos/
3. A calculadora tem que abrir normalmente. Se o navegador oferecer
   **Instalar app**, é sinal de que o PWA foi reconhecido.

## 3. Gerar o APK no PWABuilder

1. Abra **pwabuilder.com**.
2. Cole o link publicado — https://willtrader2020.github.io/Calculadora-impostos/ —
   e toque em **Start**.
3. Aguarde a análise: manifest, service worker e ícones devem aparecer aprovados.
4. Toque em **Package For Stores → Android** e gere o pacote.
5. Baixe o pacote gerado: dentro dele vem o APK para instalar direto no
   celular (e o AAB, se um dia quiser publicar na Play Store). Guarde a
   chave de assinatura que vier no pacote.

## Aviso

Estimativa simplificada para comparação entre modelos, não é apuração oficial.
O teto do MEI de 2027 e as alíquotas finais de CBS/IBS dependem de confirmação.
Confirme com um contador antes de abrir ou fechar empresa.
