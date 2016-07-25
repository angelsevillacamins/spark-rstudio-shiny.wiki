#  A Shiny application example: glm-sparkr-docker

This is a Shiny application used as a toy example to test the capabilities of a Spark cluster based on Docker.

![glm-sparkr-docker snapshot](images/glm-sparkr-docker.png)

## The ui.R file

Just a check box group and an action button to run the model. Model parameters are presented with tableOutput.

```sh
library(shiny)
shinyUI(fluidPage(

  # Application title.
  titlePanel("GLM with SparkR in a docker cluster"),
  
  # Sidebar
  sidebarLayout(
    sidebarPanel(
      h3("GLM Model mpg ~ wt + ..."),
      checkboxGroupInput("variables",
        label = h4("1. Variables:"),
        choices = list("cyl [Number of cylinders]" = "cyl",
          "disp [Displacement (cu.in.)]" = "disp",
          "hp [Gross horsepower]" = "hp",
          "drat [Rear axle ratio]" = "drat",
          "qsec [1/4 mile time]" = "qsec",
          "vs [V/S]" = "vs",
          "am [Transmission type]" = "am",
          "gear [Number of forward gears]" = "gear",
          "carb [Number of carburetors]" = "carb"
          )),
      
      actionButton("regression","Launch regression"),
      h4(a("SparkR server master",
           href="http://glmsparkrdocker.inbionova.com:8080/",
           target="_blank"))
    ),
    
    # Main Panel
    mainPanel(
      h4("2. Model formula. ", span("Wait until the formula is shown to
        finish initialization of the SparkR server",
        style = "color:red")),
      verbatimTextOutput("formula"),
      
      h4("3. Model output. ",span("Be patient in the first run",
        style = "color:red")),
      tableOutput("model")
    )
  )
))
```
## The server.R file

1. When the application is open, SparkR and a new SQLContext are initialized to connect R with the Spark server. 
  ```sh
  library(shiny)
  library(datasets)
  # Spark server initialization
  library(SparkR, lib.loc = c(file.path(Sys.getenv("SPARK_HOME"), "R", "lib")))
  sparkR.stop()
  sc <- sparkR.init(master = "spark://master:7077",
                    sparkEnvir = list(spark.executor.memory="4g"))
  sqlContext <- sparkRSQL.init(sc)
  ```

2. Data from the mtcars dataset is transformed into DataFrame format and it is loaded in the SQLContext. Additionally, data is pulled into a cluster-wide in-memory cache to allow model fitting within seconds.
  ```sh
  #Transfrom mtcars into DataFrame format
  DF <- createDataFrame(sqlContext, mtcars)
  cache(DF)
  ```

3. The formula of the linear model is generated with the variables selected by the user.
  ```sh
  shinyServer(function(input, output,session) {
    # Compute the formula text in a reactive expression
    formulaText <- reactive({
      if (is.null(input$variables)) return("mpg ~ wt")
      else return(paste("mpg ~ wt",
                        paste(input$variables, collapse = " + ")
                        , sep = " + "))
    })
  ```

4. The glm function from the MLlib library is used for fitting this linear model.
  ```sh
    # Compute the GLM model
    model <- eventReactive(input$regression, {
       SparkR::glm(as.formula(formulaText()),
                   data = DF, family = "gaussian")
    })
  ```

5. When finished, model parameters values are displayed, as well as their statistics.
  ```sh
    # Return the formula text for printing
    output$formula <- renderText({
      formulaText()
    })
    # Return model coefficients for printing
    output$model <- renderTable({
      data.frame(summary(model())$coefficients)
    })
  ```

6. Stop the SparkR connection when the application web page is closed.
  ```sh
    # Stop SparkR after closing the session
    session$onSessionEnded(function() {
      sparkR.stop()
    })
  })
  ```