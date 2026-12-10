# Examen Final Cloud Computing - José Coronel y Kevin Carrascal

Infraestructura como Código en AWS con **CloudFormation** y **GitHub Actions** para la empresa ficticia *CloudComputing Electiva S.A.*

| Integrante | Código | Responsabilidad |
|---|---|---|
| José Coronel (Integrante 1) | 0192202 | `s3.yml`, `iam.yml`, `security.yml`, `deploy.yml` |
| Kevin Carrascal (Integrante 2) | 0192201 | `ec2.yml`, `alb-asg.yml`, `automation.yml`, `destroy.yml` |

Asignatura: Cloud Computing, Ingeniería de Sistemas UFPSO. Docente: Wilder Andrés Duarte Neira.

## Arquitectura

- **VPC por defecto** con subredes públicas en varias Zonas de Disponibilidad e **Internet Gateway**.
- **Application Load Balancer** (puerto 80) que reparte el tráfico a un **Target Group**.
- **Auto Scaling Group** con **Launch Template** (versiones 1 y 2), **Warm Pool** y acciones programadas.
- **EC2 estática** con **Elastic IP** que descarga `app/app.zip` desde S3, lo publica con Apache y sube logs.
- **Bucket S3 privado** con `app/`, `logs/deploy/` y `logs/debug/`.
- **IAM**: política de mínimo privilegio (`s3:GetObject` en `app/*`, `s3:PutObject` en `logs/*`), rol e Instance Profile.
- **Security Groups**: ALB, EC2 pública e instancias del ASG.

## Estructura del repositorio

```
.github/
└── workflows/
    ├── deploy.yml        (José)
    └── destroy.yml       (Kevin - pendiente)
app/
└── index.html            (aplicación web que se empaqueta en app.zip)
templates/
├── s3.yml                (José - Stack 1)
├── iam.yml               (José - Stack 2)
├── security.yml          (José - Stack 3)
├── ec2.yml               (Kevin - Stack 4, pendiente)
├── alb-asg.yml           (Kevin - Stack 5, pendiente)
└── automation.yml        (Kevin - Stack 6, pendiente)
README.md
```

## Nomenclatura

Sufijo obligatorio: `-Jose-Coronel-0192202-Kevin-Carrascal-0192201`

| Stack | Nombre del stack |
|---|---|
| 1 | `S3-Storage-Jose-Coronel-0192202-Kevin-Carrascal-0192201` |
| 2 | `IAM-Security-Jose-Coronel-0192202-Kevin-Carrascal-0192201` |
| 3 | `SecurityGroups-Jose-Coronel-0192202-Kevin-Carrascal-0192201` |
| 4 | `EC2-Jose-Coronel-0192202-Kevin-Carrascal-0192201` |
| 5 | `ALB-ASG-Jose-Coronel-0192202-Kevin-Carrascal-0192201` |
| 6 | `Automation-Jose-Coronel-0192202-Kevin-Carrascal-0192201` |

El bucket usa minúsculas: `s3-jose-coronel-0192202-kevin-carrascal-0192201-<ID de cuenta>`.

## Exports disponibles para los stacks 4, 5 y 6

Usar con `!ImportValue`:

| Export | Valor |
|---|---|
| `BucketName-Jose-Coronel-0192202-Kevin-Carrascal-0192201` | Nombre del bucket |
| `BucketArn-Jose-Coronel-0192202-Kevin-Carrascal-0192201` | ARN del bucket |
| `InstanceProfileName-Jose-Coronel-0192202-Kevin-Carrascal-0192201` | Instance Profile para EC2 y Launch Template |
| `InstanceProfileArn-Jose-Coronel-0192202-Kevin-Carrascal-0192201` | ARN del Instance Profile |
| `RoleName-Jose-Coronel-0192202-Kevin-Carrascal-0192201` | Rol IAM de EC2 |
| `ALBSecurityGroupId-Jose-Coronel-0192202-Kevin-Carrascal-0192201` | SG del ALB |
| `EC2PublicSecurityGroupId-Jose-Coronel-0192202-Kevin-Carrascal-0192201` | SG de la EC2 estática |
| `WebInstancesSecurityGroupId-Jose-Coronel-0192202-Kevin-Carrascal-0192201` | SG de las instancias del ASG |
| `VpcId-Jose-Coronel-0192202-Kevin-Carrascal-0192201` | VPC por defecto |

Ejemplo:

```yaml
IamInstanceProfile:
  Name: !ImportValue InstanceProfileName-Jose-Coronel-0192202-Kevin-Carrascal-0192201
```

El workflow también envía estos parámetros a los stacks 4, 5 y 6 (si la plantilla no los declara, se ignoran):

- `VpcId`: VPC por defecto
- `SubnetIds`: subredes por defecto separadas por coma (sirve para `List<AWS::EC2::Subnet::Id>`)
- `BucketName`: bucket del Stack 1

La aplicación queda en `s3://<bucket>/app/app.zip`. El rol permite `GetObject` en `app/*` y `PutObject` en `logs/*`, así que los logs deben ir en `logs/deploy/` y `logs/debug/`.

## Workflow de despliegue (`deploy.yml`)

Un único job `deploy` que solo corre con **push a `main`**:

1. Deploy S3 Stack (también empaqueta `app/` en `app.zip` y lo sube a `app/`)
2. Deploy IAM Stack
3. Deploy Security Stack
4. Deploy EC2 Stack
5. Deploy ALB-ASG Stack
6. Deploy Automation Stack

### Secrets requeridos (Settings > Secrets and variables > Actions)

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `AWS_SESSION_TOKEN` (solo si la cuenta usa credenciales temporales, por ejemplo AWS Academy)
- Variable opcional `AWS_REGION` (por defecto `us-east-1`)

## Costos (capa gratuita)

Usar solo `t2.micro` o `t3.micro`, volúmenes gp3 mínimos y la VPC por defecto (sin NAT Gateway). Ejecutar `destroy.yml` al terminar las evidencias.

## GitFlow

- `main`: única rama que despliega a AWS. Protegida.
- `develop`: integración. Protegida.
- `feature/*`: desarrollo individual.

Reglas en `main` y `develop`: Pull Request obligatorio, 1 aprobación, se descartan aprobaciones viejas con nuevos commits y no se permite saltar las reglas. El autor de un PR no puede aprobarlo, así que cada PR lo aprueba el otro integrante.

## Pasos para Kevin

1. Aceptar la invitación de colaborador.
2. Revisar y **aprobar** el PR `feature/stacks-jose-coronel` → `develop`; luego hacer merge.
3. Crear `feature/stacks-kevin-carrascal` desde `develop` actualizado.
4. Agregar `templates/ec2.yml`, `templates/alb-asg.yml`, `templates/automation.yml` y `.github/workflows/destroy.yml` (orden inverso: Automation, ALB-ASG, EC2, Security, IAM, S3; el bucket se vacía solo al borrar el Stack 1).
5. Abrir PR hacia `develop` para que José lo apruebe.
6. José (dueño del repo) configura los secrets de AWS. Luego se abre el PR `develop` → `main`. El merge a `main` dispara el despliegue.
