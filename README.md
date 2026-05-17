# Mise-en-place-GPO-avec-powershell
Mise en place de GPO avec windows server 2022 et deux machines Windows 11
[README(1).md](https://github.com/user-attachments/files/27936770/README.1.md)
# Lab — GPO : Notifications & Blocage Windows Update sur Laptops

## Environnement

| Machine | Rôle | OS |
|---|---|---|
| WIN-UI39PMJB67B | Contrôleur de domaine | Windows Server 2019 |
| SEQUENCER | Laptop client | Windows 11 |
| Test | Laptop client | Windows 11 |

- **Domaine** : `sccm.lab`
- **OU cible** : `OU=Laptops,DC=sccm,DC=lab`
- **GPO** : `GPO-WU-Notification-Laptops`

---

## Étape 1 — Création de l'OU et du GPO

```powershell
Import-Module ActiveDirectory
Import-Module GroupPolicy

$domain = "sccm.lab"
$dc     = "DC=sccm,DC=lab"

# Créer l'OU Laptops
New-ADOrganizationalUnit -Name "Laptops" `
    -Path $dc `
    -ProtectedFromAccidentalDeletion $false

# Créer le GPO
New-GPO -Name "GPO-WU-Notification-Laptops" -Comment "Notif MAJ laptops"

# Lier le GPO à l'OU
New-GPLink -Name "GPO-WU-Notification-Laptops" `
    -Target "OU=Laptops,$dc" `
    -Enforced No
```

### Déplacer les laptops dans l'OU

```powershell
$dc = "DC=sccm,DC=lab"
$ouTarget = "OU=Laptops,$dc"

$laptops = @("SEQUENCER", "Test")

foreach ($name in $laptops) {
    $computer = Get-ADComputer -Identity $name
    Move-ADObject -Identity $computer.DistinguishedName `
                  -TargetPath $ouTarget
    Write-Host "Déplacé : $name" -ForegroundColor Cyan
}
```

---

## Étape 2 — Paramètres Windows Update via GPO

```powershell
$GPO  = "GPO-WU-Notification-Laptops"
$key  = "HKLM\Software\Policies\Microsoft\Windows\WindowsUpdate\AU"
$key2 = "HKLM\Software\Policies\Microsoft\Windows\WindowsUpdate"

# Notifier uniquement (pas de téléchargement auto)
Set-GPRegistryValue -Name $GPO -Key $key `
    -ValueName "AUOptions" -Type DWord -Value 2

# Activer la gestion par GPO
Set-GPRegistryValue -Name $GPO -Key $key `
    -ValueName "NoAutoUpdate" -Type DWord -Value 0

# Pas de redémarrage automatique si user connecté
Set-GPRegistryValue -Name $GPO -Key $key `
    -ValueName "NoAutoRebootWithLoggedOnUsers" -Type DWord -Value 1

# Afficher toutes les notifications
Set-GPRegistryValue -Name $GPO -Key $key2 `
    -ValueName "SetUpdateNotificationLevel" -Type DWord -Value 1

# Délai avant redémarrage planifié : 5 min
Set-GPRegistryValue -Name $GPO -Key $key `
    -ValueName "RebootRelaunchTimeout" -Type DWord -Value 5

# Répéter la demande de redémarrage toutes les 30 min
Set-GPRegistryValue -Name $GPO -Key $key `
    -ValueName "RebootWarningTimeout" -Type DWord -Value 30
```

| Paramètre | Valeur | Description |
|---|---|---|
| AUOptions | 2 | Notifie sans télécharger |
| NoAutoUpdate | 0 | GPO actif |
| NoAutoRebootWithLoggedOnUsers | 1 | Pas de reboot forcé |
| SetUpdateNotificationLevel | 1 | Toutes les notifications |
| RebootRelaunchTimeout | 5 | Délai reboot en minutes |
| RebootWarningTimeout | 30 | Rappel reboot en minutes |

---

## Étape 3 — Script de notification (msg.exe)

Déposer dans `\\sccm.lab\SYSVOL\sccm.lab\scripts\Check-Updates-Notify.ps1`

```powershell
$sysvol = "\\sccm.lab\SYSVOL\sccm.lab\scripts\Check-Updates-Notify.ps1"

$lines = @(
    '$session  = New-Object -ComObject Microsoft.Update.Session',
    '$searcher = $session.CreateUpdateSearcher()',
    '$result   = $searcher.Search("IsInstalled=0 AND Type=''Software''")',
    '$count    = $result.Updates.Count',
    'if ($count -gt 0) {',
    '    $msg = "Ce poste a $count mise(s) a jour manquante(s). Merci de le mettre a jour."',
    '    msg * $msg',
    '    if (-not [System.Diagnostics.EventLog]::SourceExists("WU-Notify")) {',
    '        New-EventLog -LogName Application -Source "WU-Notify" -ErrorAction SilentlyContinue',
    '    }',
    '    Write-EventLog -LogName Application -Source "WU-Notify" -EventId 1001 -EntryType Warning -Message "MAJ manquantes : $count" -ErrorAction SilentlyContinue',
    '}'
)

$lines | Out-File $sysvol -Encoding UTF8 -Force
```

> **Note** : `msg.exe` est utilisé à la place des Toast WinRT car plus fiable sur Windows 11 sans dépendances externes.

---

## Étape 4 — Tâche planifiée (déploiement sur les laptops)

```powershell
$script   = "\\sccm.lab\SYSVOL\sccm.lab\scripts\Check-Updates-Notify.ps1"
$trigger1 = New-ScheduledTaskTrigger -AtLogOn
$trigger2 = New-ScheduledTaskTrigger -RepetitionInterval (New-TimeSpan -Hours 2) -Once -At "00:00"
$action   = New-ScheduledTaskAction -Execute "powershell.exe" `
            -Argument "-ExecutionPolicy Bypass -NonInteractive -WindowStyle Hidden -File `"$script`""
$settings = New-ScheduledTaskSettingsSet -ExecutionTimeLimit (New-TimeSpan -Minutes 5) `
            -MultipleInstances IgnoreNew

Register-ScheduledTask -TaskName "WU-Check-Notify" `
    -Trigger $trigger1,$trigger2 `
    -Action $action `
    -Settings $settings `
    -RunLevel Limited -Force
```

La tâche s'exécute :
- À chaque connexion utilisateur
- Toutes les 2 heures

---

## Étape 5 — Désactivation du service Windows Update (GUI gpmc.msc)

Via l'éditeur GPO :
```
Computer Configuration
→ Preferences
→ Control Panel Settings
→ Services
→ New → Service
```

| Champ | Valeur |
|---|---|
| Action | Remplacer |
| Nom du service | wuauserv |
| Type de démarrage | Désactivé |
| Action du service | Arrêter le service |

> **Note** : Windows 11 remet le service en `Manuel` automatiquement car c'est un service protégé. C'est pourquoi on bloque aussi via les clés de registre (étape 6).

---

## Étape 6 — Blocage Windows Update via registre (GUI gpmc.msc)

Via l'éditeur GPO :
```
Computer Configuration
→ Preferences
→ Windows Settings
→ Registry
→ New → Registry Item
```

| Ruche | Chemin | Valeur | Type | Données |
|---|---|---|---|---|
| HKLM | SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU | DisableWindowsUpdateAccess | REG_DWORD | 1 |
| HKLM | SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate | DisableWindowsUpdateAccess | REG_DWORD | 1 |

---

## Étape 6 — Vérification

```powershell
# Vérifier le GPO appliqué
gpresult /r /scope computer | findstr "GPO-WU"

# Vérifier la tâche planifiée
Get-ScheduledTask -TaskName "WU-Check-Notify"

# Vérifier les clés de registre
Get-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate" `
    -Name "DisableWindowsUpdateAccess"

# Consulter les logs
Get-EventLog -LogName Application -Source "WU-Notify" -Newest 10
```

---

## Résultat final

- Les laptops de l'OU reçoivent une **popup `msg.exe`** dès qu'ils ont des MAJ manquantes
- La notification se déclenche à la **connexion** et toutes les **2 heures**
- Les événements sont **loggés** dans l'Application Event Log (EventID 1001, source WU-Notify)
- L'accès à Windows Update est **bloqué** via les clés de registre GPO

---

## Commandes utiles

```powershell
# Forcer l'application du GPO
gpupdate /force

# Tester le script manuellement
powershell.exe -ExecutionPolicy Bypass -File "\\sccm.lab\SYSVOL\sccm.lab\scripts\Check-Updates-Notify.ps1"

# Voir tous les ordinateurs de l'OU
Get-ADComputer -Filter * -SearchBase "OU=Laptops,DC=sccm,DC=lab" | Select Name

# Voir le GPO lié à l'OU
Get-GPInheritance -Target "OU=Laptops,DC=sccm,DC=lab" | Select -Expand GpoLinks
```
