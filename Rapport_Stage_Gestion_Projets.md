# Rapport de Stage : Application Web de Gestion de Projets

---

## 1. Identification du Stage

**Stagiaire** : [Votre nom et prénom]  
**Entreprise d'accueil** : **Attijari Bank**  
**Service / Département** : Direction des Systèmes d'Information  
**Tuteur professionnel** : **Houssem Jrad**  
**Tuteur académique** : [Nom de votre enseignant référent]  
**Période** : [Date de début] au [Date de fin]  
**Durée** : [X semaines/mois]  
**Formation** : [Licence Professionnelle / Master / BTS / DUT...]  
**Établissement** : [Nom de votre école/université]

---

## 2. Présentation de l'Entreprise

### 2.1 Attijari Bank

**Attijari Bank** est l'une des principales banques tunisiennes, filiale du groupe Attijariwafa bank, un acteur majeur de la Banking en Afrique. Avec un réseau de plus de [X] agences à travers tout le territoire tunisien, la banque accompagne des millions de clients dans leurs projets bancaires au quotidien.

### 2.2 La Direction des Systèmes d'Information

Au sein d'Attijari Bank, la Direction des Systèmes d'Information (DSI) est responsable de :

- **La maintenance et l'évolution** des applications bancaires existantes
- **Le développement** de nouvelles solutions digitales pour les clients et les agents
- **La sécurité** des systèmes d'information et la conformité réglementaire
- **La transformation numérique** de la banque

C'est au sein de ce service dynamique et stimulant que s'est déroulé mon stage.

---

## 3. Présentation du Projet

### 3.1 Contexte et Problématique

Dans un environnement bancaire de plus en plus digitalisé, la gestion efficace des projets informatiques devient un enjeu stratégique. Les équipes de développement et de maintenance au sein de la DSI d'Attijari Bank Needed un outil centralisé permettant de :

- **Coordonner les efforts** entre les différentes équipes de développeurs
- **Suivre l'avancement** des projets et des livrables
- **Assigner et tracer** les tâches attribuées à chaque membre
- **Gérer les priorités** en fonction des enjeux métier
- **Faciliter la communication** entre les collaborateurs

Les méthodes traditionnelles (tableurs Excel, communications fragmentées par email) ne permettaient plus une visibilité globale sur l'état d'avancement des travaux, ni un suivi efficace des charges de travail de chaque équipe.

### 3.2 Objectifs du Stage

L'objectif principal de ce stage, encadré par **Houssem Jrad**, était de concevoir et développer une application web complète de gestion de projets pour les équipes de la DSI.

**Fonctionnalités attendues :**

- **Gestion centralisée des projets** : CRUD complet avec description détaillée
- **Organisation hiérarchique** : Système Projet → Tâche → Sous-tâche
- **Suivi des statuts** : À faire, En cours, Terminé
- **Gestion des priorités** : Basse, Moyenne, Haute, Critique
- **Système d'authentification** : Login/Mot de passe avec rôles (Admin/Utilisateur)
- **Interface d'administration** : Tableau de bord avec statistiques
- **Interface utilisateur** : Vue simplifiée avec visualisation Kanban

---

## 4. Étude des Technologies Utilisées

### 4.1 Stack Technologique Frontend

| Technologie | Version | Description |
|-------------|---------|-------------|
| **Angular** | 22.1.0 | Framework JavaScript/TypeScript pour applications SPA |
| **Angular Material** | 22.0.6 | Composants UI Material Design |
| **Angular CDK** | 22.1.0 | Outils de développement (drag & drop) |
| **RxJS** | 7.8.0 | Programmation réactive avec Observables |
| **TypeScript** | 6.0.2 | Superset typé de JavaScript |
| **Chart.js** | 4.5.1 | Visualisation de données (graphiques) |
| **ng2-charts** | 10.0.0 | Wrapper Angular pour Chart.js |
| **ng-select** | 23.5.0 | Composant de sélection avancée |

### 4.2 Outils de Développement

| Outil | Purpose |
|-------|---------|
| **Angular CLI** 22.0.7 | Génération et gestion du projet Angular |
| **Prettier** 3.8.1 | Formatage automatique du code |
| **Vitest** 4.0.8 | Framework de tests unitaires |
| **Git** | Gestion de versions |

### 4.3 Stack Technologique Backend

Le backend, développé avec **Spring Boot**, comprend :

- **Spring Security** : Authentification et autorisation JWT
- **Spring Data JPA** : Couche d'accès aux données
- **MySQL** : Base de données relationnelle
- **API REST** : Communication JSON avec le frontend

---

## 5. Architecture de l'Application

### 5.1 Architecture Générale

L'application suit une architecture **client-serveur** moderne avec séparation claire :

```
┌─────────────────────────────────────────────────────────────┐
│           Application de Gestion de Projets                 │
├───────────────────────────┬─────────────────────────────────┤
│     Frontend (Angular)    │     Backend (Spring Boot)       │
│                           │                                 │
│  • FrontOffice (Users)    │  • API REST                    │
│  • BackOffice (Admin)     │  • Authentification JWT        │
│  • Services HTTP          │  • Spring Security             │
│  • Routing Angular        │  • Spring Data JPA             │
│                           │  • MySQL                       │
└───────────────────────────┴─────────────────────────────────┘
```

### 5.2 Structure du Projet Frontend

```
gestion-projets-frontend/
├── src/app/
│   ├── components/
│   │   ├── login/                    # Authentification
│   │   ├── register/                 # Inscription
│   │   ├── frontoffice/              # Interface utilisateur
│   │   │   ├── layout/               
│   │   │   ├── projets/              
│   │   │   ├── board/                # Vue Kanban
│   │   │   └── dashboard/            
│   │   └── backoffice/               # Interface d'administration
│   │       ├── layout/               
│   │       ├── admin-dashboard/      # Dashboard admin
│   │       ├── gestion-projets/      
│   │       ├── gestion-taches/       
│   │       ├── gestion-sous-taches/  
│   │       ├── gestion-utilisateurs/ 
│   │       ├── statistiques/         
│   │       ├── projet-form/          
│   │       └── tache-form/           
│   ├── models/                       # Interfaces TypeScript
│   │   ├── projet.ts
│   │   ├── tache.ts
│   │   ├── sous-tache.ts
│   │   └── utilisateur.ts
│   ├── services/                     # Services HTTP
│   │   ├── auth.service.ts
│   │   ├── projet.service.ts
│   │   ├── tache.service.ts
│   │   ├── sous-tache.service.ts
│   │   └── utilisateur.service.ts
│   ├── guards/                       # Guards de protection
│   │   └── auth.guard.ts
│   └── app.routes.ts                 # Configuration des routes
```

### 5.3 Modèles de Données

#### Entité Projet
```typescript
interface Projet {
  id?: number;
  nom: string;
  description: string;
  dateCreation?: Date;
  taches?: Tache[];
}
```

#### Entité Tâche
```typescript
enum Statut {
  A_FAIRE = 'A_FAIRE',
  EN_COURS = 'EN_COURS',
  TERMINE = 'TERMINE'
}

enum Priorite {
  BASSE = 'BASSE',
  MOYENNE = 'MOYENNE',
  HAUTE = 'HAUTE',
  CRITIQUE = 'CRITIQUE'
}

interface Tache {
  id?: number;
  titre: string;
  description: string;
  statut: Statut;
  priorite: Priorite;
  dateEcheance?: Date;
  projetId?: number;
  sousTaches?: SousTache[];
}
```

#### Entité Utilisateur
```typescript
enum Role {
  ADMIN = 'ADMIN',
  UTILISATEUR = 'UTILISATEUR'
}

interface Utilisateur {
  id?: number;
  email: string;
  nom: string;
  prenom: string;
  role: Role;
  actif: boolean;
}
```

---

## 6. Fonctionnalités Développées

### 6.1 Module d'Authentification

#### 6.1.1 Connexion (Login)

Le système d'authentification permet aux collaborateurs d'Attijari Bank de se connecter de manière sécurisée :

**Fonctionnalités :**
- Formulaire de connexion avec validation des champs (email, mot de passe)
- Appel API vers le backend pour vérification des identifiants
- Stockage des informations utilisateur en session (localStorage)
- Redirection automatique selon le rôle :
  - **Administrateurs** → `/admin` (BackOffice)
  - **Utilisateurs** → `/fo/projets` (FrontOffice)

**Code du service d'authentification :**

```typescript
@Injectable({ providedIn: 'root' })
export class AuthService {
  private apiUrl = 'http://localhost:8082/api/auth';
  
  currentUser = signal<Utilisateur | null>(null);
  isAuthenticated = signal(false);

  constructor() {
    const savedUser = localStorage.getItem('currentUser');
    if (savedUser) {
      this.currentUser.set(JSON.parse(savedUser));
      this.isAuthenticated.set(true);
    }
  }

  login(credentials: LoginRequest): Observable<LoginResponse> {
    return this.http.post<LoginResponse>(`${this.apiUrl}/login`, credentials).pipe(
      tap(response => {
        if (response.success) {
          this.currentUser.set(response.utilisateur);
          this.isAuthenticated.set(true);
          localStorage.setItem('currentUser', JSON.stringify(response.utilisateur));
        }
      })
    );
  }

  isAdmin(): boolean {
    return this.currentUser()?.role === Role.ADMIN;
  }

  logout(): void {
    this.currentUser.set(null);
    this.isAuthenticated.set(false);
    localStorage.removeItem('currentUser');
    this.router.navigate(['/login']);
  }
}
```

### 6.2 Module BackOffice (Administration)

#### 6.2.1 Tableau de Bord Administrateur

Le dashboard admin affiche les indicateurs clés pour le suivi des projets :

**KPIs présentés :**
- Nombre total de projets
- Nombre total de tâches
- Tâches terminées vs tâches en cours
- Nombre d'utilisateurs
- Taux d'avancement global (%)

**Gestion de l'état avec Angular Signals :**

```typescript
export class AdminDashboardComponent implements OnInit {
  totalProjets = signal(0);
  totalTaches = signal(0);
  tauxAvancement = signal(0);
  loading = signal(true);

  ngOnInit(): void {
    this.loadData();
  }

  loadData(): void {
    this.projetService.getAll().subscribe({
      next: (projets) => this.totalProjets.set(projets.length)
    });

    this.tacheService.getAll().subscribe({
      next: (taches) => {
        const terminees = taches.filter(t => t.statut === Statut.TERMINE).length;
        this.tauxAvancement.set(
          taches.length > 0 ? Math.round((terminees / taches.length) * 100) : 0
        );
        this.loading.set(false);
      }
    });
  }

  getProgressColor(): string {
    const taux = this.tauxAvancement();
    if (taux < 30) return '#EF4444';
    if (taux < 60) return '#F59E0B';
    if (taux < 80) return '#3B82F6';
    return '#22C55E';
  }
}
```

#### 6.2.2 Gestion des Projets

**Route** : `/admin/projets`

**Fonctionnalités :**
- Liste de tous les projets
- Boutons d'édition et de suppression
- Formulaire de création/modification
- Confirmation avant suppression

```typescript
projets = signal<Projet[]>([]);

deleteProjet(id: number): void {
  if (confirm('Voulez-vous vraiment supprimer ce projet ?')) {
    this.projetService.delete(id).subscribe({
      next: () => this.loadProjets()
    });
  }
}
```

#### 6.2.3 Gestion des Tâches

**Route** : `/admin/taches`

**Fonctionnalités :**
- Liste des tâches avec filtrage par projet
- Affichage des statuts avec code couleur :
  - **À faire** : Gris/ Gris
  - **En cours** : Orange
  - **Terminé** : Vert
- Gestion des priorités (Basse, Moyenne, Haute, Critique)
- Dates d'échéance optionnelles

```typescript
getStatutClass(statut: Statut): string {
  switch(statut) {
    case Statut.A_FAIRE: return 'status-todo';
    case Statut.EN_COURS: return 'status-inprogress';
    case Statut.TERMINE: return 'status-done';
    default: return '';
  }
}
```

#### 6.2.4 Gestion des Sous-tâches

**Route** : `/admin/sous-taches`

**Fonctionnalités :**
- CRUD complet des sous-tâches
- Association à une tâche parente
- Cases à cocher pour marquer comme terminée
- Basculement rapide du statut

```typescript
toggleSousTache(id: number): void {
  this.sousTacheService.toggle(id).subscribe({
    next: () => this.loadData()
  });
}
```

#### 6.2.5 Gestion des Utilisateurs

**Route** : `/admin/utilisateurs`

**Fonctionnalités :**
- Liste des utilisateurs avec avatars (initiales)
- CRUD complet (création, modification, suppression)
- Gestion des rôles (ADMIN, UTILISATEUR)
- Statut actif/inactif
- Hachage sécurisé des mots de passe

```typescript
getInitials(user: Utilisateur): string {
  return (user.prenom?.[0] || '') + (user.nom?.[0] || '');
}
```

#### 6.2.6 Module Statistiques

**Route** : `/admin/statistiques`

**Fonctionnalités :**
- Graphiques via Chart.js / ng2-charts
- Répartition des tâches par statut
- Répartition des tâches par priorité
- Indicateurs visuels pour le pilotage

### 6.3 Module FrontOffice (Utilisateur)

#### 6.3.1 Liste des Projets

**Route** : `/fo/projets`

Vue simplifiée permettant aux utilisateurs de visualiser les projets auxquels ils ont accès.

#### 6.3.2 Vue Board (Kanban)

**Route** : `/fo/board`

**Fonctionnalités :**
- Drag & drop des tâches entre colonnes (via Angular CDK)
- Trois colonnes : À faire, En cours, Terminé
- Mise à jour automatique du statut lors du déplacement
- Interface intuitive et fluide

```typescript
import { CdkDragDrop, moveItemInArray, transferArrayItem } from '@angular/cdk/drag-drop';

drop(event: CdkDragDrop<Tache[]>) {
  if (event.previousContainer === event.container) {
    moveItemInArray(event.container.data, event.previousIndex, event.currentIndex);
  } else {
    transferArrayItem(
      event.previousContainer.data,
      event.container.data,
      event.previousIndex,
      event.currentIndex
    );
    // Mise à jour du statut de la tâche via API
  }
}
```

---

## 7. Aspects Techniques

### 7.1 Composants Standalone (Angular 22)

Tous les composants utilisent le mode **standalone**, simplifiant l'architecture :

```typescript
@Component({
  selector: 'app-gestion-projets',
  standalone: true,
  imports: [CommonModule, RouterModule],
  templateUrl: './gestion-projets.html',
  styleUrls: ['./gestion-projets.css']
})
export class GestionProjetsComponent implements OnInit {
  projets = signal<Projet[]>([]);
  loading = signal(false);
  // Logique du composant
}
```

### 7.2 Signals Angular

Angular Signals pour une gestion fine de l'état réactif :

```typescript
// Déclaration
projets = signal<Projet[]>([]);
loading = signal(false);

// Mise à jour réactive
this.projets.set(data);

// Lecture
const count = this.projets().length;
```

### 7.3 Programmation Réactive avec RxJS

Gestion des flux asynchrones avec Observables :

```typescript
this.projetService.getAll().subscribe({
  next: (data) => this.projets.set(data),
  error: (err) => console.error('Erreur:', err)
});
```

### 7.4 Protection des Routes

Système de protection par Guards :

```typescript
@Injectable({ providedIn: 'root' })
export class authGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}
  
  canActivate(): boolean {
    if (this.authService.isAuthenticated()) {
      return true;
    }
    this.router.navigate(['/login']);
    return false;
  }
}

export const routes: Routes = [
  { path: 'login', component: LoginComponent },
  { 
    path: 'admin',
    canActivate: [adminGuard],  // Réservé aux admins
    component: BackofficeLayoutComponent,
    children: [
      { path: '', component: AdminDashboardComponent },
      { path: 'projets', component: GestionProjetsComponent },
      { path: 'taches', component: GestionTachesComponent },
      { path: 'utilisateurs', component: GestionUtilisateurs },
      { path: 'statistiques', component: StatistiquesComponent }
    ]
  }
];
```

---

## 8. Installation et Configuration

### 8.1 Prérequis

- Node.js >= 18.0.0
- npm >= 9.0.0
- Angular CLI 22.0.7+
- Backend Spring Boot déployé (port 8082)

### 8.2 Installation

```bash
# Cloner le projet
git clone <url-du-repo>
cd gestion-projets-frontend

# Installer les dépendances
npm install

# Lancer le serveur de développement
ng serve
```

L'application est accessible à l'adresse : **http://localhost:4200**

### 8.3 Configuration

Modifier `src/environments/environment.ts` :

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:8082/api'
};
```

### 8.4 Build de Production

```bash
ng build --configuration production
```

Les fichiers compilés sont générés dans le répertoire `dist/gestion-projets-frontend/`.

---

## 9. Difficultés Rencontrées et Solutions

| Difficulté | Solution Adoptée |
|------------|------------------|
| **Découverte d'Angular 22** | Formation intensive via la documentation officielle Angular et les tutoriels en ligne. Utilisation des nouvelles fonctionnalités (Signals, Standalone Components) |
| **Compréhension des Signals** | Différenciation entre RxJS (flux complexes) et Signals (état simple). Applications pratiques dans les composants |
| **Intégration du Drag & Drop avec Angular CDK** | Étude approfondie de la documentation Angular CDK. Réalisation de tests progressifs |
| **Intégration de Chart.js** | Utilisation du wrapper ng2-charts pour une intégration native avec Angular |
| **Collaboration avec le backend** | Travail en étroite collaboration avec l'équipe backend, documentation partagée des endpoints API |
| **Gestion des rôles et permissions** | Implémentation de Guards Angular pour la protection des routes selon le rôle utilisateur |

---

## 10. Compétences Acquises

### 10.1 Compétences Techniques

- **Angular 22** : Composants standalone, Signals, routing, services HTTP
- **TypeScript** : Typage strict, interfaces, génériques
- **Angular Material** : Composants UI Material Design
- **Angular CDK** : Drag & drop, fonctionnalités avancées
- **RxJS** : Observables, opérateurs (pipe, tap, map), gestion des flux asynchrones
- **REST API** : Consommation de services web, gestion des erreurs HTTP
- **Authentification** : JWT, Spring Security, gestion des sessions
- **Git** : Gestion de versions, branches, merges, pull requests

### 10.2 Compétences Méthodologiques

- **Analyse des besoins** : Recueil et formalisation des exigences fonctionnelles
- **Conception** : Architecture applicative, modélisation des données
- **Travail en équipe** : Collaboration avec le tuteur et l'équipe backend
- **Documentation** : Rédaction de la documentation technique
- **Tests** : Vérification et validation des fonctionnalités
- **Respect des délais** : Planning et livrables

---

## 11. Bilan du Stage

### 11.1 Objectifs Atteints

Le stage au sein d'**Attijari Bank**, encadré par **Houssem Jrad**, m'a permis de développer une application web complète et fonctionnelle de gestion de projets. L'utilisation d'**Angular 22** avec ses nouvelles fonctionnalités (Signals, Standalone Components) a représenté un défi technique stimulant.

**Résultats obtenus :**
- Une application fonctionnelle répondant aux besoins exprimés
- Une architecture claire et maintenable
- Une interface utilisateur intuitive
- Un système d'authentification sécurisé
- Une séparation claire des rôles Admin/Utilisateur
- Des graphiques de statistiques pour le pilotage

### 11.2 Apprentissages Clés

Ce stage m'a permis de :

1. **Appliquer mes connaissances théoriques** acquises en formation dans un contexte professionnel réel
2. **Découvrir l'environnement bancaire** et ses contraintes (sécurité, performance, fiabilité)
3. **Travailler avec des technologies modernes** (Angular 22, TypeScript 6, Signals)
4. **Collaborer efficacement** avec une équipe technique
5. **Gérer un projet complet** de A à Z (conception, développement, tests, documentation)

---

## 12. Perspectives d'Évolution

L'application pourrait être enrichie par les fonctionnalités suivantes pour une utilisation en production au sein d'Attijari Bank :

1. **Notifications** : Alertes email pour les tâches en retard
2. **Mode collaboratif** : Commentaires sur les tâches, mentions utilisateur
3. **Pièces jointes** : Upload de fichiers sur les tâches
4. **Vue calendrier** : Affichage des échéances sur un calendrier
5. **Rapports exportables** : Génération de rapports PDF/Excel
6. **Internationalisation** : Support multi-langues (arabe, français, anglais)
7. **Application PWA** : Installation offline sur poste
8. **Intégration** : Connexion avec les outils existants de la banque

---

## 13. Remerciements

Je tiens à adresser mes sincères remerciements à :

- **Houssem Jrad**, mon tuteur professionnel, pour son encadrement, sa patience et ses précieux conseils tout au long de ce stage
- L'équipe de la Direction des Systèmes d'Information d'**Attijari Bank** pour son accueil chaleureux
- Les développeurs backend pour leur collaboration et leur disponibilité
- L'ensemble du personnel d'Attijari Bank pour cette expérience enrichissante

---

## Conclusion

Ce stage au sein d'**Attijari Bank**, encadré par **Houssem Jrad**, fut une expérience extrêmement formatrice. J'ai pu mettre en pratique les connaissances théoriques acquises en cours tout en découvrant les réalités du développement d'applications bancaires professionnelles.

L'utilisation d'**Angular 22**, avec ses nouvelles fonctionnalités (Signals, Standalone Components), m'a confronté aux technologies les plus récentes du développement frontend, me préparant efficacement à mon insertion professionnelle dans le domaine du développement web.

Ce projet m'a également permis de comprendre l'importance du travail en équipe, de la communication et de la documentation dans un projet informatique d'envergure. Je sors de ce stage avec des compétences techniques renforcées et une vision plus claire de mon projet professionnel.

---

**Rédigé par** : [Votre nom et prénom]  
**Encadrant professionnel** : **Houssem Jrad** (Attijari Bank)  
**Date** : [Date de rédaction]  
**Formation** : [Intitulé de votre formation]  
**Établissement** : [Nom de votre école/université]

---

## Annexes

### Annexe A : Diagramme de Classes

```
┌─────────────────┐       ┌─────────────────┐
│   Utilisateur   │       │     Projet      │
├─────────────────┤       ├─────────────────┤
│ - id            │       │ - id            │
│ - email         │       │ - nom           │
│ - nom           │       │ - description   │
│ - prenom        │◄──────┤ - dateCreation  │
│ - motDePasse    │       │                 │
│ - role          │       │ 1       *       │
│ - actif         │       └────────┬────────┘
└─────────────────┘                │
                                   1
                                   │
                                   ▼
                           ┌─────────────────┐       ┌─────────────────┐
                           │      Tache      │       │   SousTache     │
                           ├─────────────────┤       ├─────────────────┤
                           │ - id            │       │ - id            │
                           │ - titre         │       │ - titre         │
                           │ - description   │       │ - description   │
                           │ - statut        │       │ - terminee      │
                           │ - priorite      │       │                 │
                           │ - dateEcheance  │       │         1       │
                           │                 │       └────────┬────────┘
                           │        1        │                │
                           └────────┬────────┘                1
                                    │
                                    *
                           ┌────────┴────────┐
                           │                 │
                           ▼                 ▼
                     (multiple sous-tâches par tâche)
```

### Annexe B : Commandes Utiles

```bash
# Création d'un nouveau composant
ng generate component components/backoffice/gestion-projets

# Création d'un service
ng generate service services/projet

# Création d'un guard
ng generate guard guards/auth

# Linting du code
npm run lint

# Formatage du code
npm run format

# Exécution des tests
ng test

# Build de production
ng build --configuration production
```

### Annexe C : Capture d'Écrans (à insérer)

- Login
- Dashboard Admin
- Gestion des projets
- Gestion des tâches
- Vue Board Kanban
- Statistiques

---

*Document rédigé dans le cadre du rapport de stage - Attijari Bank*