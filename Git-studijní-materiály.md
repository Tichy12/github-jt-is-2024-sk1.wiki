## Základní git příkazy 
- `git clone`
- `git fetch`
- `git branch`
- `git pull` 
- `git push`

## Identifikace pro Git

### Ověření, jak je to nastaveno aktuálně 
- `git config user.name `
- `git config user.email`

### Nastavení vaší identifikace pro commity na školních počítačích
- `git config user.name ` "Jméno Příjmení"
- `git config user.email` "jmeno.prijmeni@tul.cz"

### Nastavení vaší identifikace pro commity na domácích počítačích
- `git config --global user.name ` "Jméno Příjmení"
- `git config --global user.email` "jmeno.prijmeni@tul.cz"

### Zrušení identifikace (pro všechny repa v počítači)
- `git config --global --unset user.name ` "Jméno Příjmení"
- `git config --global --unset user.email` "jmeno.prijmeni@tul.cz"
