# Schema Database Concessionario Auto Usate

## Tabella: `marche`

| Nome Colonna | Tipo | Attributi | 
|---|---|---| 
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT | 
| `nome_produttore` | VARCHAR(30) | NOT NULL | 
| `modello` | VARCHAR(30) | NOT NULL | 
| `data_uscita` | DATE | NOT NULL | 

## Tabella: `auto_usate`

| Nome Colonna | Tipo | Attributi | 
|---|---|---|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT |
| `marca` | VARCHAR(30) | NOT NULL | 
| `prezzo` | DECIMAL(12,2) | NOT NULL | 
| `data_immatricolazione` | DATE | NOT NULL | 
| `chilometraggio` | MEDIUMINT | NOT NULL | 
| `cilindrata` | MEDIUMINT | NOT NULL | 
| `classe_emissioni` | VARCHAR(15) | NULL | 
| `colore` | VARCHAR(30) | NULL | 
| `numero_porte` | TINYINT | NOT NULL | 
| `numero_proprietari` | TINYINT | DEFAULT 1 | 
| `descrizione` | TEXT | NULL | 
