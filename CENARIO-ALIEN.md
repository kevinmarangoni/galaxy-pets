# Cenário alien (Claude) para a cena do Mundo 2

Tudo está em `ReplicatedStorage.CenarioAlien`. São peças ancoradas, com CanCollide desligado, exceto a passarela. A frente de todos os modelos é **-Z**. Use `PivotTo`.

## Nave
- Pivô no centro do casco (`PrimaryPart = Casco`). Caixa de 137 × 39 × 131. O centro da caixa fica em (0, 7.6, -12) em relação ao pivô.
- Nariz em Z = -76. Motores atrás em Z ≈ +53.
- **Três luzes da frente:** `LuzFrente1`, `LuzFrente2` e `LuzFrente3` (Neon, com SpotLight). Para a cena "três pontos de luz acendem", deixe Transparency 1 ou SpotLight.Enabled = false e acenda uma de cada vez.
- **Cabine:** `Vidro` é uma cunha de vidro na frente, em (0, 10.5, -43). Os dois bancos `Banco` ficam em X = -5 e X = +5, Z = -30, com o assento em Y = 8.6.
  - Nima no banco da esquerda: pivô em (-5, 8.6, -30.5).
  - Tico/pet no banco da direita: pivô em (5, 8.6, -30.5).
  - Para o Tico "colar o rosto no vidro", a cabeça dele fica perto de (0, 11, -38).
- **Porta lateral** no lado esquerdo (-X): `Porta` (painel escuro) em (-25.5, -0.5, -11), 8 de largura e 10 de altura. Atrás dela fica `PortaDentro` (luz). Para abrir, deslize a `Porta` em +Z ou deixe Transparency 1.
- **Passarela de luz:** `Passarela` vai de X = -25.5 até X = -65.5, em Y = -5.3 (piso) e Z = -11, com 6 de largura. As listras são `PassarelaLuz`. Para "se estender", aumente Size.X de 0 até 40 e mantenha a ponta presa na porta.
- Rastro dos motores: ParticleEmitter `Rastro` nas peças `MotorFogo`.

## Nima (pilota)
- Pivô **nos pés**, frente -Z, altura de 8.3.
- Braços: os submodelos `BracoEsq` e `BracoDir` têm o pivô no ombro. Para apontar, gire com `braco:PivotTo(ombro * CFrame.Angles(...))`.

## Tico (copiloto, 4 mãos)
- Pivô **nos pés**, frente -Z, altura de 7.7.
- Braços: os submodelos `BracoCimaEsq`, `BracoCimaDir`, `BracoBaixoEsq` e `BracoBaixoDir` têm o pivô no ombro. Para acenar com as quatro mãos, gire cada um em Z.

## Planeta
- Pivô no centro. Raio de 120, anéis até 560 de diâmetro, inclinados.
- **Doze luzes apagadas:** `Luz1` a `Luz12`, no lado -Z. Para acender uma, use `Color = luz:GetAttribute("CorAcesa")`, `Material = Neon` e `luz.Brilho.Enabled = true`.
- É grande. Para a cena "Nima aponta o planeta", coloque-o a uns 600 a 1000 studs. Com StreamingEnabled, ele precisa estar perto do jogador ou ser clonado no cliente.

Fotos: `fotos-pets/cena-nave-gigante.jpg`, `cena-nima-e-tico.jpg`, `cena-planeta-aneis.jpg`.
