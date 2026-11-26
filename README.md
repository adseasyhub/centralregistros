# Central Registros

Protótipo de página estática para solicitação intermediada de segunda via de certidão de nascimento. O conteúdo e a interface estão em `index.html`; não há dependências, etapa de build ou backend.

## Visualização local

Abra `index.html` no navegador ou inicie um servidor estático na raiz do projeto:

```sh
python3 -m http.server 8000
```

Depois, acesse http://localhost:8000.

## Estado atual

Este projeto é somente uma demonstração de interface. O formulário valida os campos no navegador e exibe uma mensagem; ele não envia nem armazena os dados, e não há checkout integrado. Não use dados pessoais reais neste protótipo.

Antes de usar publicamente como serviço:

- substitua os campos de identificação e contato da empresa no rodapé;
- revise os termos, avisos e política de privacidade com responsáveis apropriados;
- confirme e atualize os valores ilustrativos de taxas e serviços;
- implemente e valide o envio seguro dos dados e o fluxo de pagamento em um backend adequado.

## Publicação no GitHub Pages

Para publicar a versão estática como demonstração, no GitHub abra **Settings → Pages**, escolha **Deploy from a branch**, selecione `main` e a pasta `/ (root)`, e salve. A publicação torna o conteúdo público; conclua a revisão dos placeholders e não inclua dados pessoais ou segredos no repositório.
