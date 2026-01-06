# TP 12 : Service SOAP avec Apache CXF

> **Auteur** : Ilyas MICHICH  
> **Date** : Janvier 2026  
> **Technologies** : Java, Apache CXF, JAX-WS, SOAP, WSDL

## 📖 Description

Implémentation d'un **Web Service SOAP** utilisant **Apache CXF** avec JAX-WS. Ce projet démontre la création de services conformes aux standards SOAP/WSDL.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Client SOAP                                │
│              (WSDL Consumer)                                 │
└─────────────────────┬───────────────────────────────────────┘
                      │ SOAP/XML
                      ▼
┌─────────────────────────────────────────────────────────────┐
│              Apache CXF Framework                            │
│          (SOAP Engine, WSDL Generation)                     │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│              Service Implementation                          │
│           (@WebService, @WebMethod)                         │
└─────────────────────────────────────────────────────────────┘
```

## 🔑 Annotations JAX-WS

- `@WebService` : Déclare un service web
- `@WebMethod` : Expose une méthode
- `@WebParam` : Paramètre d'opération

## 🚀 Déploiement

```bash
mvn clean package
# WSDL disponible à: http://localhost:8080/services?wsdl
```

---

**TP 12** - Service SOAP Apache CXF  
*Projet réalisé par Ilyas MICHICH - Janvier 2026*
