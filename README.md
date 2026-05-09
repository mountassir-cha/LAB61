\# Crée le fichier et ajoute du contenu

@"

\# 🔐 Audit de sécurité mobile – InsecureBankv2



\*\*Date\*\* : 08 mai 2026  

\*\*Analyste\*\* : \[Votre nom]  

\*\*Environnement\*\* : Mobexler VM (Debian)  

\*\*Outil d'analyse\*\* : MobSF v4.0.6 (Mobile Security Framework)  

\*\*Type d'analyse\*\* : Statique



\---



\## 📱 Application analysée



| Champ | Valeur |

|-------|--------|

| Nom | InsecureBankv2 |

| Package | com.android.insecurebankv2 |

| Version | 1.0 |

| Taille | 3.3 Mo |

| Hash SHA‑256 | b18af2a0e44d7634bbcdf93664d9c78a2695e050393fcfbb5e8b91f902d194a4 |



\---



\## 🧠 Résumé exécutif



L'application \*\*InsecureBankv2\*\* présente \*\*de multiples vulnérabilités critiques\*\* :

\- Signature v1 seulement (faille Janus)

\- Mode debug activé (android:debuggable=true)

\- SDK cible très ancienne (API 22 / Android 5.1)

\- Composants exportés sans protection

\- Activités vulnérables à \*\*StrandHogg 2.0\*\*



👉 \*\*Verdict : niveau de risque CRITICAL\*\* → ne doit pas être utilisé en production.



\---



\## 🧩 Scores MobSF



| Catégorie | Score / État |

|-----------|---------------|

| Security Score (global) | Non disponible (MobSF v4.0.6) |

| High severity alerts | 6 |

| Warning alerts | 7 |

| Info alerts | 1 |



\---



\## 🔍 Vulnérabilités critiques



| # | Vulnérabilité | Severity | Composant / source |

|---|---------------|----------|--------------------|

| 1 | Janus vulnerability | HIGH | Signature v1 uniquement |

| 2 | Debug enabled | HIGH | android:debuggable=true |

| 3 | StrandHogg 2.0 | HIGH | PostLogin, DoTransfer, ViewStatement, ChangePassword |

| 4 | SDK cible trop ancienne | HIGH | minSdk=15, targetSdk=22 |

| 5 | Composants exportés | WARNING | Activities, Provider, Receiver |

| 6 | AllowBackup activé | WARNING | android:allowBackup=true |



\---



\## 🧩 Composants exportés (exported=true)



| Type | Nom |

|------|-----|

| Activity | com.android.insecurebankv2.PostLogin |

| Activity | com.android.insecurebankv2.DoTransfer |

| Activity | com.android.insecurebankv2.ViewStatement |

| Activity | com.android.insecurebankv2.ChangePassword |

| Content Provider | com.android.insecurebankv2.TrackUserContentProvider |

| Broadcast Receiver | com.android.insecurebankv2.MyBroadCastReceiver |



\---



\## 🔐 Permissions dangereuses



\- android.permission.ACCESS\_COARSE\_LOCATION

\- android.permission.GET\_ACCOUNTS



\---



\## 🌐 Configuration réseau



| Paramètre | Valeur |

|-----------|--------|

| network\_security\_config.xml | Absent |

| android:usesCleartextTraffic | Non spécifié → par défaut (HTTP autorisé sur API 22) |

| Risques | Trafic en clair possible |



\---



\## 📁 Fichiers générés lors de l'analyse



"@ | Out-File -Encoding UTF8 README.md



Write-Host "✅ Fichier README.md créé avec succès !" -ForegroundColor Green

