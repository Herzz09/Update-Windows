# Update-Windows-Programs

**Header:**

**Dev: herzz09**

**Date: 11/29/2026**

**Name: Update-Programs.bat**

A Windows batch script that updates your apps (via `winget`), Windows and drivers in a single run.

## Languages

**English** · [Português](#português) · [Español](#español)

## Features

- Interface in English, Spanish or Portuguese
- Updates apps one by one and leaves those that need administrator rights for the end
- Installs Windows and driver updates (`PSWindowsUpdate` module)
- Automatically answers installer pop-ups that only need “OK”
- Saves a log in `data/` and a final report in `report.txt`

## Requirements

Windows 10 or 11, internet connection and an administrator account. If `winget` is missing, the script tries to install it.

## Download

1. [Download the ZIP](https://github.com/Herzz09/Update-Programs/archive/refs/heads/main.zip) (or click **Code → Download ZIP**).
2. Extract **all** files. Keep the `scripts` folder next to `Update-Programs.bat`.

Or with Git:

```
git clone https://github.com/Herzz09/Update-Programs.git
```

## Usage

1. Save your work and close your programs.
2. Double-click `Update-Programs.bat`.
3. Choose a language and accept the administrator prompt.

> **Warning:** the PC restarts 60 seconds after the updates finish. To cancel, press `Y` (English) or `S` (Portuguese/Spanish). Installers that stay stuck may be closed by force.

## Daily automation (optional)

Run `automation/create_schedule.bat` to start the script at the first logon of each day (you still choose the language). Run `automation/remove_chedule.bat` to remove the task. If you move the folder, create the task again.

---

## Español

Script por Batch para Windows que actualiza tus aplicaciones (con `winget`), Windows y los drivers de una sola vez.

### Funciones

- Interfaz en inglés, español o portugués
- Actualiza las apps una por una y deja para el final las que requieren administrador
- Instala actualizaciones de Windows y de drivers (módulo `PSWindowsUpdate`)
- Responde solo a las ventanas de instaladores que únicamente piden “OK”
- Guarda un registro en `data/` y un informe final en `report.txt`

### Requisitos

Windows 10 u 11, internet y una cuenta de administrador. Si falta `winget`, el script intenta instalarlo.

### Cómo descargar

1. [Descarga el ZIP](https://github.com/Herzz09/Update-Programs/archive/refs/heads/main.zip) (o haz clic en **Code → Download ZIP**).
2. Extrae **todos** los archivos. Mantén la carpeta `scripts` junto a `Update-Programs.bat`.

O con Git:

```
git clone https://github.com/Herzz09/Update-Programs.git
```

### Cómo usar

1. Guarda tu trabajo y cierra los programas.
2. Haz doble clic en `Update-Programs.bat`.
3. Elige el idioma y acepta el aviso de administrador.

> **Atención:** el PC se reinicia 60 segundos después de terminar. Para cancelar, pulsa `S` (español/portugués) o `Y` (inglés). Los instaladores bloqueados pueden cerrarse a la fuerza.

### Automatización diaria (opcional)

Ejecuta `automation/create_schedule.bat` para iniciar el script en el primer inicio de sesión de cada día (aún eliges el idioma). Ejecuta `automation/remove_chedule.bat` para eliminar la tarea. Si mueves la carpeta, crea la tarea de nuevo.

---

## Português

Script em Batch para Windows que atualiza seus aplicativos (via `winget`), o Windows e os drivers de uma só vez.

### Recursos

- Interface em inglês, espanhol ou português
- Atualiza os apps um a um e deixa para o final os que exigem administrador
- Instala atualizações do Windows e de drivers (módulo `PSWindowsUpdate`)
- Responde sozinho às janelas de instaladores que só pedem “OK”
- Salva um log em `data/` e um relatório final em `report.txt`

### Requisitos

Windows 10 ou 11, internet e uma conta de administrador. Se o `winget` não existir, o script tenta instalá-lo.

### Como baixar

1. [Baixe o ZIP](https://github.com/Herzz09/Update-Programs/archive/refs/heads/main.zip) (ou clique em **Code → Download ZIP**).
2. Extraia **todos** os arquivos. Mantenha a pasta `scripts` ao lado do `Update-Programs.bat`.

Ou com Git:

```
git clone https://github.com/Herzz09/Update-Programs.git
```

### Como usar

1. Salve seu trabalho e feche os programas.
2. Dê um duplo clique em `Update-Programs.bat`.
3. Escolha o idioma e aceite o aviso de administrador.

> **Atenção:** o PC reinicia 60 segundos após o fim das atualizações. Para cancelar, pressione `S` (português/espanhol) ou `Y` (inglês). Instaladores travados podem ser encerrados à força.

### Automação diária (opcional)

Execute `automation/create_schedule.bat` para iniciar o script no primeiro logon de cada dia (você ainda escolhe o idioma). Execute `automation/remove_chedule.bat` para remover a tarefa. Se mover a pasta, crie a tarefa de novo.

---
