# Parte 1 - Gerar Arquivos Gerber

Os arquivos que devem ser enviados são somente do tipo [GERBER](https://en.wikipedia.org/wiki/Gerber_format)
 - Todos os softwares geram esse formato, que é universal para a prototipagens de PCB

Cada software possui uma forma diferente de gerar esses arquivos, a seguir os seguintes tutorias dependendo do SW utilizado: 
- Eagle : https://learn.sparkfun.com/tutorials/using-eagle-board-layout/generating-gerbers
- Altium : http://www.micropress.com.br/wp-content/uploads/2015/12/gerando-gerber-no-altium-designer.pdf
- UltiBoard : http://www.ni.com/tutorial/6952/en/
- Orcad :  

O envio deve conter os seguintes arquivo :
 
| Descrição   |  Extensão  (Eagle e Altium) |  Pedido Simples | Pedido Completo |
|----------|:--------------|------------|----------|-------------|
| Bottom Copper |  GBL | x | x |
| Bottom Silkscreen |  GBO    |  | x|
| Bottom Soldermask| GBS | x |  x |
| Top Copper| GTL | x | x |
| Top Silkscreen | GTO | | x |
| Top Soldermask | GTS | x | x| 
| Drill File |TXT | x | x |
| Drill Station Info File |dri | x | x |
| Photoplotter Info File | gpi| x | x |
| Mill Layer | GML| x | x |
| Top Paste | GTP| x | x |

## Parte 1.1 - Verificação dos arquivos

Antes do envio é necessário verificar se os arquivos gerados correspondem ao projeto original, para isso utilize o software [GERBV](https://sourceforge.net/projects/gerbv/), que permite importarmos os arquivos gerbers e verificar sua integridade.

- Tutorial : https://www.youtube.com/watch?v=kETHp73p6ks

# Parte 2 - Upload dos arquivos 

Após a verificação dos arquivos, deve-se disponibilizar-los para download via sistema de upload de arquivos de sua preferência (**Os arquivos devem estar compactados em um arquivo .zip**) :

- DropBox
- Google Drive
- ...



# Parte 3 - Gerar pedido via github

## Conta github

Para realizar o pedido de prototipagem é necessário que o aluno possua uma conta no github, para isso basta acessar o site e fazer o cadastro gratuitamente:
 - https://github.com/join?source=header-home

## Criar Issue 

A última etapa se dá na criação de um "chamado" (issues) que conterá informações básicas sobre o pedido de prototipagem (**para isso deverá estar logado no github**). 
 - **https://github.com/NSEE/LPKF/issues/new**

O título desse issue deve conter : Nome - RA - Data alvo - Tipo , por exemplo : 

 Rafael C. - 05.00703-8 - 16/5/2016 - Simples

Na criação desse chamado, um padrão é carregado e nele o aluno deverá preencher as informações referentes a sua placa, inserir o link para download dos arquivos.