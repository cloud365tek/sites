---
title: Déployer une Landing Zone Azure avec Bicep en 30 minutes
date: 2025-02-28
author: Steven Petit
category: Azure
tags: [Azure, Bicep, Landing Zone, CAF, IaC]
excerpt: Automatisez le déploiement d'une Landing Zone conforme au Cloud Adoption Framework à l'aide de templates Bicep, management groups et Azure Policy.
readtime: 8
featured: false
---

## Pourquoi une Landing Zone ?

Une **Landing Zone Azure** est un environnement pré-configuré, sécurisé et scalable qui sert de fondation à vos charges de travail cloud. Elle garantit que chaque ressource déployée respecte dès le départ les bonnes pratiques en matière de sécurité, de gouvernance et de coûts.

Le **Cloud Adoption Framework (CAF)** de Microsoft définit les composants essentiels d'une Landing Zone :

- 🏗️ **Management Groups** — hiérarchie d'organisation
- 📋 **Azure Policy** — guardrails automatiques
- 👥 **RBAC** — contrôle d'accès basé sur les rôles
- 🔍 **Log Analytics** — centralisation des logs
- 🛡️ **Microsoft Defender for Cloud** — sécurité continue
- 🌐 **Hub & Spoke Network** — topologie réseau

---

## Structure du projet Bicep

```
landing-zone/
├── main.bicep                    # Point d'entrée
├── modules/
│   ├── managementGroups.bicep    # Hiérarchie MG
│   ├── policies.bicep            # Azure Policies
│   ├── rbac.bicep                # Assignments RBAC
│   ├── logAnalytics.bicep        # Workspace LA
│   └── network/
│       ├── hub.bicep             # VNet Hub
│       └── spoke.bicep           # VNet Spoke
└── parameters/
    ├── prod.bicepparam
    └── dev.bicepparam
```

---

## Étape 1 : Les Management Groups

```bicep
// managementGroups.bicep
targetScope = 'tenant'

param topLevelMgName string = 'Contoso'

resource rootMg 'Microsoft.Management/managementGroups@2021-04-01' = {
  name: topLevelMgName
  properties: {
    displayName: topLevelMgName
  }
}

resource platformMg 'Microsoft.Management/managementGroups@2021-04-01' = {
  name: '${topLevelMgName}-Platform'
  properties: {
    displayName: 'Platform'
    details: {
      parent: { id: rootMg.id }
    }
  }
}

resource landingZonesMg 'Microsoft.Management/managementGroups@2021-04-01' = {
  name: '${topLevelMgName}-LandingZones'
  properties: {
    displayName: 'Landing Zones'
    details: {
      parent: { id: rootMg.id }
    }
  }
}
```

---

## Étape 2 : Les Azure Policies

```bicep
// policies.bicep
targetScope = 'managementGroup'

// Policy : Exiger des tags sur toutes les ressources
resource requireTagsPolicy 'Microsoft.Authorization/policyDefinitions@2021-06-01' = {
  name: 'require-resource-tags'
  properties: {
    displayName: 'Require mandatory tags on resources'
    policyType: 'Custom'
    mode: 'Indexed'
    parameters: {
      tagName: { type: 'String' }
    }
    policyRule: {
      if: {
        field: '[concat(\'tags[\', parameters(\'tagName\'), \']\')]'
        exists: 'false'
      }
      then: {
        effect: 'deny'
      }
    }
  }
}

// Assigner la policy
resource requireTagsAssignment 'Microsoft.Authorization/policyAssignments@2021-06-01' = {
  name: 'require-env-tag'
  properties: {
    displayName: 'Require Environment tag'
    policyDefinitionId: requireTagsPolicy.id
    parameters: {
      tagName: { value: 'Environment' }
    }
  }
}
```

---

## Étape 3 : Le réseau Hub & Spoke

```bicep
// hub.bicep
param location string = resourceGroup().location
param hubVnetAddressPrefix string = '10.0.0.0/16'

resource hubVnet 'Microsoft.Network/virtualNetworks@2023-04-01' = {
  name: 'vnet-hub-prod'
  location: location
  properties: {
    addressSpace: {
      addressPrefixes: [hubVnetAddressPrefix]
    }
    subnets: [
      {
        name: 'GatewaySubnet'
        properties: { addressPrefix: '10.0.0.0/27' }
      }
      {
        name: 'AzureFirewallSubnet'
        properties: { addressPrefix: '10.0.1.0/26' }
      }
      {
        name: 'AzureBastionSubnet'
        properties: { addressPrefix: '10.0.2.0/27' }
      }
    ]
  }
}

// Azure Firewall
resource firewall 'Microsoft.Network/azureFirewalls@2023-04-01' = {
  name: 'afw-hub-prod'
  location: location
  properties: {
    sku: { name: 'AZFW_VNet', tier: 'Standard' }
    ipConfigurations: [
      {
        name: 'configuration'
        properties: {
          subnet: { id: hubVnet.properties.subnets[1].id }
          publicIPAddress: { id: firewallPip.id }
        }
      }
    ]
  }
}

resource firewallPip 'Microsoft.Network/publicIPAddresses@2023-04-01' = {
  name: 'pip-afw-hub-prod'
  location: location
  sku: { name: 'Standard' }
  properties: { publicIPAllocationMethod: 'Static' }
}
```

---

## Étape 4 : Déploiement

```bash
# 1. Login Azure
az login

# 2. Déployer les Management Groups (scope tenant)
az deployment tenant create \
  --location "westeurope" \
  --template-file modules/managementGroups.bicep \
  --parameters topLevelMgName="Contoso"

# 3. Créer le Resource Group Hub
az group create \
  --name rg-hub-connectivity-prod \
  --location "westeurope"

# 4. Déployer le Hub Network
az deployment group create \
  --resource-group rg-hub-connectivity-prod \
  --template-file modules/network/hub.bicep \
  --parameters parameters/prod.bicepparam
```

---

## Résultat final

En moins de 30 minutes, vous disposez d'une infrastructure conforme CAF avec :

| Composant | Statut |
|-----------|--------|
| Management Groups | ✅ Hiérarchie 3 niveaux |
| Azure Policy | ✅ Tags obligatoires, régions autorisées |
| Hub VNet | ✅ Firewall + Bastion |
| Log Analytics | ✅ Rétention 90 jours |
| Defender for Cloud | ✅ Plan Standard |

Le code complet est disponible sur mon [GitHub](https://github.com/steven-petit).
