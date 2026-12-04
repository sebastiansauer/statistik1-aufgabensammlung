source("renv/activate.R")

# parameters()-Tabellen (easystats) beim Rendern auf 2 Stellen runden.
# Sonst druckt df-print (kable/paged) das Objekt als rohen data.frame mit
# vielen Nachkommastellen. Gilt für alle Aufgaben, ohne sie zu ändern.
setHook(packageEvent("parameters", "onLoad"), function(...) {
  registerS3method("knit_print", "parameters_model", function(x, ...) {
    knitr::knit_print(insight::print_md(x, digits = 2), ...)
  }, envir = asNamespace("knitr"))
})
