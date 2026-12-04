# Addon Etiquette de Prix - ELTON

Add-on SAP Business One (SDK C# .NET / SAP HANA) pour la génération et l'impression d'étiquettes de prix (Standard, Promotionnel, Produit Frais, Petits Produits, Produit Emballage).

## Prérequis
- Visual Studio avec le Developer Pack **.NET Framework 4.8**
- **SAP Business One SDK** (UI API / DI API, cible `x64`)
- Base de données **SAP HANA**

## Compilation
Ouvrir `MonEtiquettePrix\MonEtiquettePrix.sln` dans Visual Studio (`Release | x64`) ou exécuter dans Developer PowerShell :
```powershell
msbuild .\MonEtiquettePrix\MonEtiquettePrix.sln /t:Rebuild /p:Configuration=Release /p:Platform=x64 /v:minimal
```
