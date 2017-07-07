No mercado brasileiro de classificados de imóveis, é muito comum o processo de importação de anúncios em massa através da leitura de arquivos XML publicados na Internet.

Além de importar os dados contidos nesses arquivos XML, também é necessário importar as fotos de cada anúncio. Cada anúncio possui uma seção com a URL dessas fotos em formato original na Internet, dessa forma:

```
    <Imovel>
      <CodigoImovel>IN4CBP3679</CodigoImovel>
      <TipoImovel>Apartamento</TipoImovel>
      <Cidade>Rio de Janeiro</Cidade>
      <Bairro>Barra da Tijuca</Bairro>
      <AreaTotal>239</AreaTotal>
      <QtdDormitorios>4</QtdDormitorios>
      <QtdSuites>2</QtdSuites>
      <Fotos>
        <Foto>
          <NomeArquivo>71001.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/71001.jpg?wm=5</URLArquivo>
          <Principal>1</Principal>
        </Foto>
        <Foto>
          <NomeArquivo>71005.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/71005.jpg?wm=5</URLArquivo>
          <Principal>0</Principal>
        </Foto>
        <Foto>
          <NomeArquivo>71003.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/71003.jpg?wm=5</URLArquivo>
          <Principal>0</Principal>
        </Foto>
        <Foto>
          <NomeArquivo>71004.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/71004.jpg?wm=5</URLArquivo>
          <Principal>0</Principal>
        </Foto>
        <Foto>
          <NomeArquivo>71009.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/71009.jpg?wm=5</URLArquivo>
          <Principal>0</Principal>
        </Foto>
        <Foto>
          <NomeArquivo>71000.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/71000.jpg?wm=5</URLArquivo>
          <Principal>0</Principal>
        </Foto>
        <Foto>
          <NomeArquivo>71006.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/71006.jpg?wm=5</URLArquivo>
          <Principal>0</Principal>
        </Foto>
        <Foto>
          <NomeArquivo>70999.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/70999.jpg?wm=5</URLArquivo>
          <Principal>0</Principal>
        </Foto>
        <Foto>
          <NomeArquivo>71008.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/71008.jpg?wm=5</URLArquivo>
          <Principal>0</Principal>
        </Foto>
        <Foto>
          <NomeArquivo>71007.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/71007.jpg?wm=5</URLArquivo>
          <Principal>0</Principal>
        </Foto>
        <Foto>
          <NomeArquivo>71010.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/71010.jpg?wm=5</URLArquivo>
          <Principal>0</Principal>
        </Foto>
        <Foto>
          <NomeArquivo>71002.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/71002.jpg?wm=5</URLArquivo>
          <Principal>0</Principal>
        </Foto>
        <Foto>
          <NomeArquivo>71011.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/71011.jpg?wm=5</URLArquivo>
          <Principal>0</Principal>
        </Foto>
        <Foto>
          <NomeArquivo>71012.jpg</NomeArquivo>
          <URLArquivo>http://paiva.inforcecode.com.br/image/71012.jpg?wm=5</URLArquivo>
          <Principal>0</Principal>
        </Foto>
      </Fotos>
    </Imovel>
```

Em sua grande maioria, um anúncio pode conter qualquer coisa entre 5 e 50 fotos.

Como você projetaria um serviço responsável por fazer o download e tratamento dessas fotos?

Escreva o código que implementa a solução projetada.

Como você trataria exceções e erros?

Como você escalaria esse serviço para fazer a importação de 1.000.000 anúncios por dia com uma média de 25 fotos cada um? Como você evitaria fazer o download de fotos já baixadas?


