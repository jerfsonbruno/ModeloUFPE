# modeloUFPE

Modelo de relatório/artigo para a Universidade Federal de Pernambuco, no estilo
"Royal Society Open Science", pensado para relatórios de disciplinas de estatística
(regressão linear, análise de dados, etc.). Disponível para **R** (pacote + template
do R Markdown).

Um exemplo de esqueleto vem pronto em
[inst/rmarkdown/templates/modeloUFPE/skeleton/skeleton.Rmd](inst/rmarkdown/templates/modeloUFPE/skeleton/skeleton.Rmd).

## Instalação e uso em R

1. Instale o pacote a partir do GitHub:

   ```r
   install.packages("remotes")
   remotes::install_github("jerfsonbruno/ModeloUFPE")
   ```

2. Depois de instalado, abra o RStudio e crie um novo documento a partir do template:

   **File > New File > R Markdown... > From Template > "Modelo de Relatorio do Laboratorio para UFPE"**

   O RStudio vai criar uma pasta nova já com o `.Rmd` de exemplo e todos os arquivos de
   apoio (`.cls`, `.bst`, logo, `.bib`).

   Se preferir fazer isso pelo console em vez da interface do RStudio:

   ```r
   rmarkdown::draft(
     "relatorio.Rmd",
     template = "modeloUFPE",
     package = "modeloUFPE",
     edit = FALSE
   )
   ```

3. Edite o `.Rmd` gerado com sua própria análise e gere o PDF:

   ```r
   rmarkdown::render("relatorio.Rmd")
   ```

![Captura de Tela 2022-02-21 às 12 36 08](https://user-images.githubusercontent.com/46202934/154986341-348641db-872b-45be-a483-82d57e6ae13f.png)
