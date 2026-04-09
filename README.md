# 🌱 AgroMind AI — Plataforma de Monitoramento Agrícola com Inteligência Artificial

<div align="center">

![AgroMind AI](https://img.shields.io/badge/AgroMind-AI-22c55e?style=for-the-badge&logo=leaf&logoColor=white)
![Status](https://img.shields.io/badge/Status-Ativo-22c55e?style=for-the-badge)
![Residência](https://img.shields.io/badge/Residência_Tecnológica-SiDi-3b82f6?style=for-the-badge)
![Atividade](https://img.shields.io/badge/Atividade-1-f59e0b?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)

**Plataforma SaaS AgTech com Computer Vision, IoT e Edge Computing para monitoramento inteligente de lavouras brasileiras**

*Residência Tecnológica SiDi — Abril 2025*
**Autor: Vinícius Guiará**

---

| 🌾 4.250 ha | 🎯 94% Precisão IA | 💰 R$280/ha Economia | 🏗️ 3 Camadas | ⚡ 500ms Latência |
|:-----------:|:-----------------:|:--------------------:|:------------:|:-----------------:|
| Área Monitorada | Detecção de Doenças | Economia por Safra | Arquitetura | Edge Inference |

</div>

---

## 📋 Índice

- [Sobre o Projeto](#-sobre-o-projeto)
- [Ramo de Atividade](#-ramo-de-atividade)
- [Arquitetura de Hardware](#-arquitetura-de-hardware)
- [Pilha de Software](#-pilha-de-software)
- [Equipamentos](#-equipamentos)
- [Protocolos de Comunicação](#-protocolos-de-comunicação)
- [Estimativa de Custos](#-estimativa-de-custos)
- [Pontos Críticos](#-pontos-críticos)
- [Planos de Ação](#-planos-de-ação)
- [Dashboard](#-dashboard)
- [Como Usar](#-como-usar)
- [Referências](#-referências)

---

## 🚀 Sobre o Projeto

A **AgroMind AI** é uma startup brasileira do setor **AgTech**, fundada em 2023, com sede em Campinas-SP. A plataforma combina **Visão Computacional**, **Machine Learning** e **IoT** para monitoramento inteligente de lavouras de soja, milho e cana-de-açúcar.

> 💡 Modelo de negócio **B2B SaaS** com cobrança por hectare monitorado — **R$85/ha/mês**

### 🤖 Casos de Uso com IA

| Modelo | Função | Resultado |
|--------|--------|-----------|
| 🔍 `YOLOv8` fine-tuned | Detecção de doenças (ferrugem, míldio, antracnose + 18 patologias) | **94% precisão** |
| 📈 `LSTM` PyTorch | Previsão de produtividade via séries temporais NDVI | **±4,2% erro médio** |
| 🌿 `Random Forest` | Otimização de insumos por talhão | **-23% em defensivos** |
| 🖼️ `ResNet-50` fine-tuned | Classificação de estágio de infestação (leve/grave) | Estado da arte |

---

## 🌾 Ramo de Atividade


---

## 🏗️ Arquitetura de Hardware

A arquitetura segue o padrão **Field → Edge → Cloud**, garantindo operação resiliente mesmo em regiões com conectividade instável.


### 🔗 Legenda de Conexões

| Cor | Protocolo | Uso |
|-----|-----------|-----|
| 🔵 Azul | REST / gRPC | Comunicação Cloud interna |
| 🟢 Verde | WiFi 5GHz · LoRa | Telemetria do campo |
| 🟠 Laranja | Ethernet · LAN · 1GbE | Rede local Edge |
| 🔵 Ciano | 4G/LTE · API SAT | Satélite e internet |
| 🟡 Amarelo tracejado | — | Alimentação solar |

---

## 🛠️ Pilha de Software

### ⚙️ Backend & Infraestrutura

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apache-kafka&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-623CE4?style=flat-square&logo=terraform&logoColor=white)

| Tecnologia | Versão | Função | Justificativa |
|-----------|--------|--------|---------------|
| Python | 3.11 | Linguagem principal | Ecossistema ML robusto |
| FastAPI | Latest | Framework API REST | Async nativo, 300% mais rápido que Flask |
| Celery + Redis | — | Processamento assíncrono | Filas de tarefas para inferência |
| Apache Kafka | MSK | Streaming de eventos | Ingestão de dados IoT em tempo real |
| Docker + Kubernetes | EKS | Containerização | Escalabilidade e portabilidade |
| Terraform | — | IaC | Provisionamento reproduzível na AWS |

### 🤖 IA & Machine Learning

![PyTorch](https://img.shields.io/badge/PyTorch-2.1-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLOv8-Ultralytics-00FFFF?style=flat-square)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![SageMaker](https://img.shields.io/badge/SageMaker-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

| Tecnologia | Função | Justificativa |
|-----------|--------|---------------|
| PyTorch 2.1 + TorchVision | Framework de Deep Learning | State-of-art em visão computacional |
| YOLOv8 (Ultralytics) | Detecção de doenças e pragas | Real-time, 94% precisão |
| ResNet-50 fine-tuned | Classificação de estágio | Leve/grave por talhão |
| LSTM PyTorch | Séries temporais NDVI | Previsão 30 dias antecedência |
| Random Forest scikit-learn | Otimização de insumos | Interpretável, treino rápido |
| OpenCV + Rasterio | Processamento GeoTIFF/NDVI | Pipeline de imagens multiespectrais |
| MLflow | MLOps tracking e deploy | Versionamento de modelos |
| AWS SageMaker | Pipeline de treino | Treinamento distribuído em GPU |

### 🎨 Frontend & Mobile

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet.js-199900?style=flat-square&logo=leaflet&logoColor=white)

| Tecnologia | Função |
|-----------|--------|
| React 18 + TypeScript | Dashboard web SPA performática e type-safe |
| Recharts | Gráficos e visualizações responsivos |
| Leaflet.js | Mapas de talhões com layers GeoJSON/NDVI |
| React Native | App móvel iOS e Android (código compartilhado) |

### 🗄️ Banco de Dados

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-336791?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=flat-square&logo=amazons3&logoColor=white)

| Tecnologia | Função |
|-----------|--------|
| PostgreSQL 15 (RDS Multi-AZ) | Dados relacionais — usuários, fazendas, alertas |
| TimescaleDB | Séries temporais — NDVI, sensores, histórico climático |
| Redis 7 | Cache de sessões, Celery broker, pub/sub |
| AWS S3 (120TB) | Data Lake — imagens brutas de drones e satélites |

### 🔧 DevOps & Observabilidade

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

| Tecnologia | Função |
|-----------|--------|
| GitHub Actions | Automação CI/CD |
| Prometheus | Monitoramento de métricas |
| Grafana | Dashboards e alertas de infraestrutura |
