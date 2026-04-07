# Tp-
Moyenne des élèves 
# Classe Étudiant
class Etudiant:
    def __init__(self, nom, note):
        self.nom = nom
        self.note = note

# Liste des étudiants
etudiants = [
    Etudiant("Jean", 15),
    Etudiant("Pierre", 12),
    Etudiant("Marie", 18),
    Etudiant("Sophie", 14),
    Etudiant("Thomas", 16),
]

# Fonction pour trier les étudiants par note
def trier_etudiants(etudiants):
    return sorted(etudiants, key=lambda x: x.note, reverse=True)

# Fonction pour calculer la moyenne de la classe
def calculer_moyenne(etudiants):
    total = sum(etudiant.note for etudiant in etudiants)
    return total / len(etudiants)

# Fonction pour trouver la note maximale
def trouver_note_max(etudiants):
    return max(etudiant.note for etudiant in etudiants)

# Fonction pour trouver la note minimale
def trouver_note_min(etudiants):
    return min(etudiant.note for etudiant in etudiants)

# Fonction pour compter le nombre d'étudiants
def compter_etudiants(etudiants):
    return len(etudiants)

# Trier les étudiants par note
etudiants_tries = trier_etudiants(etudiants)

# Calculer la moyenne de la classe
moyenne = calculer_moyenne(etudiants)

# Trouver la note maximale
note_max = trouver_note_max(etudiants)

# Trouver la note minimale
note_min = trouver_note_min(etudiants)

# Compter le nombre d'étudiants
nombre_etudiants = compter_etudiants(etudiants)

# Afficher les résultats
print("Étudiants triés par note :")
for etudiant in etudiants_tries:
    print(f"{etudiant.nom} : {etudiant.note}")

print(f"\nMoyenne de la classe : {moyenne:.2f}")
print(f"Note maximale : {note_max}")
print(f"Note minimale : {note_min}")
print(f"Nombre d'étudiants : {nombre_etudiants}")
