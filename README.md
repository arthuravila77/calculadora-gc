git init
git branch -M main
git add .
git commit -m "chore: configuração inicial"
git remote add origin https://github.com/SEU_USUARIO/calculadora-gc.git
git push -u origin main


mkdir calculadora-gc && cd calculadora-gc
echo "# Projeto Calculadora - Arthur" > README.md
echo "__pycache__/" > .gitignore

cat > calc.py << 'EOF'
def add(a,b): return a+b
def sub(a,b): return a-b
def mul(a,b): return a*b
def div(a,b): return a/b if b!=0 else "Erro: div 0"
EOF

cat > main.py << 'EOF'
from calc import add, sub, mul, div
print("2+3 =", add(2,3))
EOF

git init
git branch -M main
git add .
git commit -m "chore: configuração inicial do repositório e README"
git remote add origin https://github.com/SEU_USUARIO/calculadora-gc.git
git push -u origin main

# Commit 1: adicionar potência
echo "def pow(a,b): return a**b" >> calc.py
git add calc.py
git commit -m "feat(calc): adicionar potência"

# Commit 2: atualizar README
echo "- Executar com python main.py" >> README.md
git add README.md
git commit -m "docs: atualizar instruções"

# Commit 3: melhorar main.py
echo "print('5^2 =', pow(5,2))" >> main.py
git add main.py
git commit -m "feat(main): mostrar exemplo potência"

git push

git checkout -b feature-msg
echo "print('Calculadora pronta!')" >> main.py
git commit -am "feat(main): mensagem final"
git push -u origin feature-msg

git checkout main
git merge feature-msg -m "merge: integrar feature-msg"
git push


git tag -a v1.0 -m "Baseline v1.0 - release inicial"
git push origin v1.0



