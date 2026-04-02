---
title: Mettre en place une architecture Zero Trust sur Microsoft Azure : guide complet
date: 2025-03-15
author: Steven Petit
category: Sécurité
tags: [Zero Trust, Azure, Entra ID, Sentinel, Defender]
excerpt: Le modèle Zero Trust repose sur un principe simple : ne jamais faire confiance, toujours vérifier. Découvrez comment implémenter cette architecture sur Azure étape par étape.
readtime: 12
featured: true
---

## Introduction

Le modèle **Zero Trust** est devenu la référence en matière d'architecture de sécurité moderne. Contrairement aux approches périmètriques traditionnelles qui font confiance à tout ce qui est "à l'intérieur" du réseau, Zero Trust part d'un principe fondamental :

> **"Never trust, always verify."**

Dans cet article, nous allons déployer une architecture Zero Trust complète sur Microsoft Azure en utilisant les outils natifs de l'écosystème Microsoft.

---

## Les 3 piliers du Zero Trust Microsoft

### 1. Vérifier explicitement
Authentifier et autoriser toujours en fonction de tous les points de données disponibles : identité, localisation, appareil, service, charge de travail et classification des données.

### 2. Utiliser le moindre privilège
Limiter l'accès des utilisateurs avec le JIT (Just-In-Time) et le JEA (Just-Enough-Access), les politiques adaptatives basées sur les risques et la protection des données.

### 3. Supposer la violation
Minimiser le rayon d'impact et segmenter les accès. Chiffrer de bout en bout. Utiliser l'analytique pour obtenir une visibilité, détecter les menaces et améliorer les défenses.

---

## Étape 1 : Sécuriser les identités avec Entra ID

### Activer l'Authentification Multi-Facteurs (MFA)

La première étape consiste à enforcer le MFA pour tous les utilisateurs, en commençant par les comptes à privilèges.

```powershell
# Activer les Security Defaults (MFA automatique)
$body = @{
    isEnabled = $true
    disableReasonDescription = ""
} | ConvertTo-Json

Invoke-MgGraphRequest -Method PATCH `
  -Uri "https://graph.microsoft.com/v1.0/policies/identitySecurityDefaultsEnforcementPolicy" `
  -Body $body
```

### Configurer les Conditional Access Policies

Créez une politique qui bloque l'accès depuis des pays non autorisés et enforcer le MFA pour tous les accès aux applications cloud :

1. Allez dans **Entra ID > Sécurité > Accès conditionnel**
2. Cliquez sur **Nouvelle stratégie**
3. Configurez les paramètres suivants :
   - **Utilisateurs** : Tous les utilisateurs
   - **Applications cloud** : Toutes les applications
   - **Conditions** : Risque de connexion ≥ Moyen
   - **Contrôles d'accès** : Exiger MFA

### Activer Privileged Identity Management (PIM)

PIM permet d'activer les rôles à privilèges de façon temporaire (JIT) plutôt que de les attribuer de façon permanente.

```powershell
# Assigner un rôle éligible via PIM
New-MgRoleManagementDirectoryRoleEligibilityScheduleRequest -BodyParameter @{
    action = "adminAssign"
    justification = "Attribution initiale PIM"
    roleDefinitionId = "62e90394-69f5-4237-9190-012177145e10" # Global Admin
    directoryScopeId = "/"
    principalId = "<User-Object-ID>"
    scheduleInfo = @{
        startDateTime = (Get-Date).ToUniversalTime().ToString("o")
        expiration = @{ type = "noExpiration" }
    }
}
```

---

## Étape 2 : Sécuriser les appareils avec Intune

### Configurer les politiques de conformité

Un appareil non conforme ne doit pas pouvoir accéder aux ressources de l'entreprise. Configurez dans Intune :

- **Chiffrement BitLocker** obligatoire
- **Antivirus** à jour
- **Version OS** minimale requise
- **Code PIN** complexe

### Lier Intune aux Conditional Access

Dans Entra ID, créez une politique Conditional Access qui exige la conformité de l'appareil :

```
Condition : Toutes les applications cloud
Contrôle : Exiger que l'appareil soit marqué comme conforme
```

---

## Étape 3 : Protéger les données avec Microsoft Purview

### Créer des étiquettes de sensibilité

```powershell
# Créer une étiquette de sensibilité
New-Label -Name "Confidentiel" `
  -DisplayName "Confidentiel" `
  -Tooltip "Données sensibles à usage interne uniquement" `
  -ContentType "File, Email"
```

### Configurer la DLP (Data Loss Prevention)

Créez des règles DLP pour empêcher le partage accidentel de données sensibles hors de l'organisation.

---

## Étape 4 : Surveillance avec Microsoft Sentinel

### Déployer Sentinel

```powershell
# Activer Microsoft Sentinel sur un workspace Log Analytics
az sentinel workspace create \
  --resource-group rg-security \
  --workspace-name law-sentinel-prod \
  --location "West Europe"
```

### Connecter les sources de données

Connectez les connecteurs essentiels :
- ✅ Microsoft Entra ID
- ✅ Microsoft 365 Defender
- ✅ Azure Activity
- ✅ Microsoft Defender for Cloud

### Créer une règle d'alerte

```kusto
// Détecter les connexions depuis des pays inhabituels
SigninLogs
| where TimeGenerated > ago(1h)
| where ResultType == 0
| where Location !in ("FR", "BE", "CH", "LU")
| summarize count() by UserPrincipalName, Location, IPAddress
| where count_ > 3
```

---

## Conclusion

Une architecture Zero Trust ne se déploie pas du jour au lendemain — c'est un **voyage**, pas une destination. Commencez par les identités (le périmètre le plus important), puis étendez progressivement à vos appareils, vos applications et vos données.

**Les étapes prioritaires :**
1. MFA pour tous les comptes ✅
2. Conditional Access basé sur le risque ✅
3. PIM pour les comptes à privilèges ✅
4. Conformité des appareils Intune ✅
5. Sentinel pour la détection ✅

Des questions sur cette implémentation ? N'hésitez pas à me contacter via [LinkedIn](https://linkedin.com/in/steven-petit).
