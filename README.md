# Website-build
Website for BMC centralized activities.
# 🚀 Ibis Brain - One Command Installation

## Instant Setup

### Single Command Installation

```bash
curl -fsSL https://raw.githubusercontent.com/YOUR_REPO/main/install.sh | bash
```

Or if you prefer to review first:

```bash
# Download
curl -fsSL https://raw.githubusercontent.com/YOUR_REPO/main/install.sh > install.sh

# Review
cat install.sh

# Run
chmod +x install.sh
./install.sh
```

---

## What Gets Installed

This one command installs:

✅ **Complete Web Application**
- FastAPI backend (Python)
- Next.js frontend (React/TypeScript)
- PostgreSQL database
- Nginx reverse proxy

✅ **Payment Systems** (Optional)
- BTCPay Server (Bitcoin/Lightning)
- Monero wallet (Privacy cryptocurrency)
- GNU Taler (Privacy payments)
- Stripe integration (Traditional)

✅ **Core Features**
- User authentication
- Product marketplace
- Investment platform
- AI chat interface
- Federated marketplace connections

✅ **Development Tools**
- Automated testing
- Sample data population
- Backup scripts
- Monitoring tools

---

## Installation Modes

During installation, you'll choose:

### 1. Development Mode (Recommended for Testing)
- **Time**: 5 minutes
- **Resources**: 4GB RAM, 10GB disk
- **Payments**: Mock/test mode
- **Perfect for**: Learning, UI development, Raspberry Pi testing

### 2. Production Lite (Monero Only)
- **Time**: 15 minutes
- **Resources**: 4GB RAM, 50GB disk
- **Payments**: Real Monero cryptocurrency
- **Perfect for**: Privacy-focused stores, lightweight deployment

### 3. Production Full (All Payments)
- **Time**: 30 minutes
- **Resources**: 16GB RAM, 500GB disk
- **Payments**: BTCPay + Monero + Taler + Stripe
- **Perfect for**: Complete marketplace, maximum flexibility

---

## What Happens During Installation

```
1. ✓ System requirements check
2. ✓ Docker & Docker Compose verification
3. ✓ Project structure creation
4. ✓ Secure secret generation
5. ✓ Environment configuration
6. ✓ Docker images building (10-15 min)
7. ✓ Services startup
8. ✓ Database initialization
9. ✓ Sample data population
10. ✓ Automated testing
11. ✓ Documentation generation
12. ✅ Installation complete!
```
