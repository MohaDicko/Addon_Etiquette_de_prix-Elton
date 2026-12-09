# Addon Étiquette de Prix — Elton

Add-on SAP Business One (`MonEtiquettePrix`) en C# (.NET Framework 4.8) pour la génération et l'impression d'étiquettes de prix au format PDF (iTextSharp / PDFsharp).

## Structure

- `MonEtiquettePrix the last/MonEtiquettePrix.sln` — Solution Visual Studio
- `MonEtiquettePrix the last/MonEtiquettePrix/Program.cs` — Code principal de l'add-on
- `MonEtiquettePrix the last/MonEtiquettePrix/SRF/` — Formulaires SAP Business One (`main.srf`, `selection.srf`, `gba.srf`)

## Prérequis

- Visual Studio (avec support .NET Framework 4.8)
- SAP Business One DI/UI API (`SAPbobsCOM`, `SAPbouiCOM`)
- Restauration des packages NuGet avant compilation
