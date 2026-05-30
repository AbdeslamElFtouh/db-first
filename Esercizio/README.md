# Database Concessionario Auto Usate

## Tabella: `auto_usate`

| Nome Colonna | Tipo | Attributi | 
|---|---|---|
| `id` | INT | PRIMARY KEY, AUTO_INCREMENT |
| `marca` | VARCHAR(30) | NOT NULL | 
| `prezzo` | DECIMAL(10,2) | NOT NULL | 
| `data_immatricolazione` | SMALLINT | NOT NULL | 
| `chilometraggio` | INT | NOT NULL | 
| `cilindrata` | INT | NULL | 
| `classe_emissioni` | VARCHAR(15) | NULL | 
| `colore` | VARCHAR(30) | NULL | 
| `numero_porte` | TINYINT | NOT NULL | 
| `numero_proprietari` | TINYINT | DEFAULT 1 | 
| `descrizione` | TEXT | NULL | 
