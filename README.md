# GRAFO_DYNAMO

Grafo Dynamo para extração de quantitativos no Civil 3D

Este repositório contém o grafo Dynamo Quantitativos.dyn, desenvolvido para extrair medidas geométricas e contagens de um desenho rodoviário aberto no Civil 3D e organizar os resultados em uma planilha de quantitativos.

O grafo foi utilizado como parte de uma demonstração de integração entre modelo digital, classificação de serviços e referências de custos. Ele auxilia a extração de dados do modelo; não seleciona nem valida, por si só, serviços ou composições de custos.

Conteúdo do repositório

•
Quantitativos.dyn — grafo Dynamo utilizado na demonstração.

•
README.md — instruções de uso, descrição das entradas e limitações.

•
[incluir, se autorizado] — desenho de exemplo, planilha de saída ou capturas ilustrativas.


Antes de publicar exemplos de projeto ou planilhas, confirme que há autorização para compartilhá-los e remova informações confidenciais ou identificáveis.

Requisitos

Preencha e confirme os requisitos correspondentes à versão disponibilizada do grafo:

•
Autodesk Civil 3D: [informar versão testada].

•
Dynamo integrado ao Civil 3D: [informar versão testada].

•
Sistema operacional: [informar, se relevante].

•
Dependências, pacotes ou nós externos: [informar; escrever “nenhum” somente após verificar o grafo].

O grafo deve ser aberto no Dynamo integrado ao Civil 3D, com o desenho de origem aberto. O repositório não inclui necessariamente um desenho de projeto de exemplo.

O que o grafo consulta

Na execução demonstrada, a lista de superfícies é indicada pelo usuário. No arquivo utilizado no estudo, foram informadas as superfícies Volume01 e Estrada_Datum. O grafo também consulta alinhamentos e grupos de pontos.

Superfícies e alinhamentos são listados quando associados à pasta QTO. Grupos de pontos são consultados separadamente. Para superfícies comuns, o grafo lê Surface.Area. Para superfícies de volume, consulta os volumes ajustados de corte e aterro e pode recorrer a propriedades alternativas quando necessário.

A rotina registra alinhamentos pela propriedade Length, em metros, e grupos de pontos por contagem. Quando a descrição contém partes separadas por ponto e vírgula, o fluxo pode gerar linhas distintas para corte (.01) e aterro (.02). Sem essa condição, registra apenas a maior medida; não soma automaticamente as medidas de corte e aterro.

Como executar

1.
Faça uma cópia de segurança do desenho antes de executar o grafo.

2.
Abra no Civil 3D o desenho que contém as superfícies, alinhamentos e grupos de pontos a consultar.

3.
Confira se os objetos que devem ser listados estão associados à pasta QTO, conforme a organização esperada pelo grafo.

4.
Abra o Dynamo integrado ao Civil 3D e carregue Quantitativos.dyn.

5.
Informe ou confira os nomes das superfícies requeridas pelo grafo. Os nomes usados no estudo foram Volume01 e Estrada_Datum; substitua-os pelos nomes existentes no seu desenho.

6.
Revise as entradas e o modo de execução antes de rodar o grafo.

7.
Execute o grafo e confira os resultados e as unidades para cada objeto antes de exportar ou utilizar os quantitativos.

8.
Registre a versão do desenho, do Civil 3D e do Dynamo, além das alterações feitas nas entradas.

As etapas acima são orientações gerais. Confirme a configuração das entradas diretamente no arquivo .dyn disponibilizado, pois nomes de nós, caminhos de saída e modo de execução podem variar entre versões.

Estrutura dos dados e conferência

O grafo extrai medidas geométricas ou contagens. Antes de utilizar os resultados, confira:

•
se cada objeto foi associado à superfície, alinhamento ou grupo de pontos esperado;

•
se a unidade de cada medida corresponde à unidade apresentada na saída;

•
se corte e aterro foram separados ou registrados pela maior medida, conforme a descrição do objeto;

•
se os resultados são coerentes com as propriedades do desenho e com a regra de medição do serviço.

Guarde a saída original e registre eventuais conversões de unidade em campos separados, com o fator aplicado e sua justificativa. Não substitua os valores extraídos sem preservar a proveniência do dado de origem.

Limitações de uso

O grafo não classifica autonomamente o serviço remunerável e não determina categoria ou resistência do material, método executivo, equipamento, origem do material, distância média de transporte (DMT), critérios de compactação ou regra contratual de medição. Esses atributos devem ser obtidos do projeto, de especificações ou de decisão técnica documentada.

A execução do grafo não constitui validação independente dos quantitativos. Os resultados devem ser conferidos por profissional responsável contra o desenho nativo, suas propriedades e as regras de medição aplicáveis. A seleção de serviços e de composições de custo requer análise contextual separada.

O grafo foi demonstrado em um caso de terraplenagem rodoviária no Brasil. Sua aplicação a outros projetos, versões de software, disciplinas ou jurisdições não foi validada por essa demonstração.

Reprodutibilidade

Para documentar uma execução, registre pelo menos:

•
versão ou identificação do grafo;

•
versões do Civil 3D e do Dynamo;

•
identificação e data do desenho consultado;

•
nomes das superfícies e dos objetos utilizados;

•
entradas e opções alteradas pelo usuário;

•
arquivo de saída e unidades;

•
conversões realizadas após a extração;

•
verificações e ajustes efetuados por responsável técnico.

