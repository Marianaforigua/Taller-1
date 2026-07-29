# Taller-1 código (provisional)
library(haven)

TenderosFU03_Publica_1_ <- read_dta("Downloads/TenderosFU03_Publica (1).dta")

View(TenderosFU03_Publica_1_)

tabla_cruzada <- table(
  TenderosFU03_Publica_1_$Capac_Interes,
  TenderosFU03_Publica_1_$uso_internet
)

tabla_cruzada

prop.table(tabla_cruzada, margin = 1) * 100

write.csv(
  tabla_cruzada,
  "tabla_cruzada.csv",
  row.names = TRUE
)
