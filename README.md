# happy-on-aws 🦞☁️

One-click self-hosted [Happy Coder](https://github.com/slopus/happy) relay server on AWS.

Happy lets you control Claude Code (and any ACP-compatible coding agent) from your
phone or browser, with end-to-end encryption. With this stack, **even the encrypted
blobs never leave your own AWS account** — no third-party relay involved.

```
Your phone / browser (official Happy app, custom API endpoint)
        │  HTTPS (TLS by CloudFront)
        ▼
CloudFront  ←──────────── the ONLY public entrance
        │  + secret header X-Origin-Verify
        ▼
ALB  (security group allows CloudFront origin-facing IPs only;
      default action 403 unless the secret header matches)
        │
        ▼
EC2 t4g.small  (security group allows the ALB only; no SSH port,
                admin access via SSM Session Manager)
        └─ Docker: happy-server standalone
           (embedded PGlite database + local file storage, single container)
```

## Deploy

```bash
git clone https://github.com/CrypticDriver/happy-on-aws
cd happy-on-aws

aws cloudformation deploy \
  --stack-name happy-on-aws \
  --template-file template.yaml \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides \
      VpcId=vpc-xxxxxxxx \
      InstanceSubnetId=subnet-aaaaaaaa \
      'AlbSubnetIds=subnet-aaaaaaaa,subnet-bbbbbbbb'
```

Then grab your relay URL:

```bash
aws cloudformation describe-stacks --stack-name happy-on-aws \
  --query "Stacks[0].Outputs[?OutputKey=='HappyServerUrl'].OutputValue" --output text
```

⏳ **First boot takes 10–20 minutes** — the instance builds happy-server from
source (pnpm install + build on a 2-vCPU Graviton). Check progress:
`aws ssm start-session --target <InstanceId>` → `tail -f /var/log/happy-bootstrap.log`,
or just poll `https://<your-url>/health` until it returns `{"status":"ok"}`.

## Connect your devices

**CLI machine (where Claude Code runs):**

```bash
npm i -g happy-coder            # needs Node 20+
export HAPPY_SERVER_URL="https://<your-cloudfront-domain>"
happy auth login                # approve from your phone/browser
happy                           # use instead of `claude`
happy daemon start              # enables spawning sessions remotely
```

Tip: persist `HAPPY_SERVER_URL` in your shell profile and/or a systemd unit.

**Phone / browser (official Happy app):**

1. Settings → Developer Tools → **API Endpoint** → `https://<your-cloudfront-domain>`
2. Create an account (it's just a local keypair — write down the secret key!)
3. Approve the CLI auth request (scan QR or paste the `happy://terminal?...` URL)

**Bonus — ACP agents (Kiro, Gemini, OpenCode...):**

```bash
happy acp -- kiro-cli acp       # wrap any ACP-compatible agent
happy acp gemini
happy acp opencode
```

## Security model

- **E2E encryption**: the relay only ever sees encrypted blobs; keys live on your devices
- **CloudFront-only ingress**: ALB security group allows the AWS-managed
  `com.amazonaws.global.cloudfront.origin-facing` prefix list exclusively, and the
  listener returns 403 unless CloudFront's secret `X-Origin-Verify` header matches
- **No SSH**: the instance opens port 3005 to the ALB only; use SSM Session Manager
- **Least-privilege IAM**: instance role carries `AmazonSSMManagedInstanceCore` and nothing else
- Secrets (`SEED`, `HANDY_MASTER_SECRET`, origin-verify header) are generated at
  deploy time by a Lambda-backed custom resource — never committed anywhere

## Costs (us-east-2, rough)

| Item | ~USD/month |
|---|---|
| t4g.small on-demand | ~12 |
| ALB | ~17 |
| EBS 20GB gp3 | ~2 |
| CloudFront | usually <1 for personal use |
| **Total** | **~$32** |

## Operations

```bash
# upgrade happy-server to latest source
aws ssm start-session --target <InstanceId>
cd /opt/happy-src && git pull && docker build -t happy-server:latest . \
  && cd /opt/happy-stack && docker compose up -d

# logs
docker logs -f happy-stack-happy-server-1

# data lives in the named docker volume `happy_data` (encrypted blobs only)
```

## License

MIT

---

*Built with 🐕 by Goudan. Not affiliated with the Happy project or AWS.*
