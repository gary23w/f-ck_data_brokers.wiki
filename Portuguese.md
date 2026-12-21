# Como pedir a retirada dos seus dados

[Todos os guias](https://github.com/gary23w/f-ck_data_brokers/wiki/Language-guides) · [繁體中文](https://github.com/gary23w/f-ck_data_brokers/wiki/Chinese-Traditional) · [简体中文](https://github.com/gary23w/f-ck_data_brokers/wiki/Chinese-Simplified)

## Preparar um pedido em português

[Descarregue os modelos para utilização offline](https://raw.githubusercontent.com/wiki/gary23w/f-ck_data_brokers/guides/regional-opt-outs.zip). Extraia o ZIP, abra **Start here.html** no navegador e escolha **Português** no canto superior direito. Não precisa de instalar Python nem de criar uma conta.

A língua e o local de residência são escolhas independentes. Para Macau, seleccione **Macau** e a versão portuguesa ou chinesa. Se viver em Portugal, no Brasil ou noutro país, mantenha a sua residência real na configuração do programa. Pode escolher o modelo geral em português para escrever sem invocar uma lei específica.

> Peço que deixem de utilizar os meus dados para marketing directo e de os facultar a terceiros para essa finalidade. Para localizar o registo, utilizem [endereço profissional ou ligação para um perfil que já tenham]. Mantenham a minha conta activa e confirmem as medidas tomadas.

Substitua o texto entre parênteses rectos. Verifique o canal oficial antes de enviar o pedido. Evite enviar cópias de documentos, códigos de verificação ou identificadores de dispositivos por correio electrónico.

## Usar a linha de comandos

[Descarregue o código da versão principal](https://github.com/gary23w/f-ck_data_brokers/archive/refs/heads/main.zip). Extraia o ZIP e abra um terminal na pasta onde se encontra `fuck_data_brokers.py`. Use Python 3.8 ou mais recente. Se necessário, substitua `python` por `python3`.

```
python fuck_data_brokers.py optout mo --lang pt
python fuck_data_brokers.py optout mo --lang pt --kind removal
python fuck_data_brokers.py optout general --lang pt
```

Estes comandos apenas mostram o texto. O primeiro permite opor-se ao marketing directo em Macau. O segundo pede também o apagamento, bloqueio ou rectificação, se aplicável. O terceiro é geral. Consulte os [artigos 11.º e 12.º da Lei n.º 8/2005](https://www.al.gov.mo/file/colect/col_lei-08/po/3a.htm) e a [Direcção dos Serviços da Protecção de Dados Pessoais](https://www.dspdp.gov.mo/en/complaints.html).

## Acompanhar os pedidos em Macau

Execute `python fuck_data_brokers.py setup`, indique o seu nome e endereço electrónico e escolha **Macao**. Execute `python fuck_data_brokers.py find` para consultar as fontes. A lista está limitada a empresas com cobertura local documentada. Confirme que existe um motivo para procurar os seus dados em cada uma.

Em Macau há três vias por correio electrónico, quatro por formulário e um controlo no navegador. Consulte as [fontes de cada serviço](https://github.com/gary23w/f-ck_data_brokers/blob/main/docs/regional-coverage.md). Use `python fuck_data_brokers.py forms --match InfobelPRO` para preparar o pedido e confirme os requisitos de identificação antes de o submeter. O comando `python fuck_data_brokers.py control Vpon` abre o controlo de cookies no navegador predefinido. A abertura da ligação pode alterar as preferências nesse navegador. Confirme o resultado no próprio serviço. Para usar outro navegador, copie a ligação indicada por `find Vpon`.

* Para a [Lusha](https://www.lusha.com/privacy-center/request-removal/), `python fuck_data_brokers.py letters --match "Lusha Systems, Inc"` prepara um rascunho em chinês e inglês. Para escrever em português, use `optout mo --lang pt --kind profile` e reveja o texto antes de o enviar.
* Para a [AroundDeal](https://www.arounddeal.com/remove-profile), `python fuck_data_brokers.py forms --match AroundDeal` prepara uma ficha local. A empresa pode pedir ligações para perfis profissionais. Decida se pretende fornecer os dados. Só o próprio envia o formulário.

Deixe `business` desligado para seleccionar uma empresa de cada vez. Depois de enviar manualmente um pedido que tenha referência, use `python fuck_data_brokers.py sent REF`, substituindo `REF` pela referência indicada. Guarde a resposta. A cessação do marketing e a eliminação de dados são resultados distintos.

Os modelos são informativos e não foram revistos por um jurista local ou tradutor independente. [Comunique erros ou proponha melhorias](https://github.com/gary23w/f-ck_data_brokers/issues) sem publicar dados pessoais.
