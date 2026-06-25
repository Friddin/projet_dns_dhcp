# 🖧 Projet DNS/DHCP avec DDNS dynamique — Lab VirtualBox

> **Projet de fin de module — Administration Systèmes & Réseaux**
> Infrastructure DNS/DHCP complète sur Ubuntu Server 22.04 avec mise à jour dynamique (DDNS)

## 📋 Description

Ce projet implémente une infrastructure réseau d'entreprise simulée sur VirtualBox :

- Serveur DNS autoritaire (BIND9) pour la zone corp.local
- Serveur DHCP (ISC DHCP Server) distribuant les adresses IP automatiquement
- Système DDNS sécurisé par clé TSIG
- Pare-feu UFW configuré

## 🏗️ Architecture

- Serveur : 192.168.10.1 (BIND9 + DHCP + UFW)
- Client Windows : 192.168.10.101
- Client Linux : 192.168.10.103
- Réseau : Host-Only 192.168.10.0/24

## ✅ Tests validés

- DNS directe : web.corp.local → 192.168.10.10
- DNS inverse : 192.168.10.1 → ns1.corp.local
- DHCP Windows et Linux
- DDNS automatique
- Résolution croisée entre clients

## 👤 Auteur

Friddin — Étudiant en Télécommunications — 2026
