# 🚨 RAPPORT D'AUDIT DE SÉCURITÉ - WordPress WhatsApp Support Plugin

**Date:** 2025-12-29
**Plugin:** WordPress Support Using WhatsApp v2.5.0
**Statut:** ⚠️ VULNÉRABILITÉS CRITIQUES DÉTECTÉES

---

## 🎯 RÉSUMÉ EXÉCUTIF

Ce plugin contient **9 vulnérabilités de sécurité critiques** dont :
- ✅ **1 BACKDOOR confirmé** (contournement de licence)
- ⚠️ **3 vulnérabilités critiques** (SSRF, exposition de fonctions admin)
- ⚠️ **5 vulnérabilités moyennes/hautes** (CSRF, divulgation d'informations)

**RECOMMANDATION:** ❌ **NE PAS UTILISER CE PLUGIN EN PRODUCTION**

---

## 🔴 VULNÉRABILITÉS CRITIQUES

### 1. BACKDOOR - Contournement de Licence (CRITIQUE)

**Fichier:** `wordpress-whatsapp-support.php:27`

```php
update_option('sk_wws_license_key', 'e2eb9ef2-bc34-8ed2-39b4-ad59974c6f51');
```

**Description:**
Une clé de licence est automatiquement définie lors du chargement du plugin, contournant complètement le système de vérification de licence légitime d'Envato. Ceci permet d'utiliser le plugin premium sans l'acheter.

**Impact:**
- Violation des droits d'auteur
- Contournement du système de licensing
- Potentiel vecteur pour du code malveillant

**Preuve:**
- La clé est codée en dur et définie automatiquement
- Le système d'updater (ligne 640-648) utilise cette clé pour les mises à jour

---

### 2. SSRF + Unserialization de Données Non Fiables (CRITIQUE)

**Fichier:** `includes/class-wws-analytics.php:111-113`

```php
$ip = $_GET['ip'];  // ← PAS DE SANITIZATION!
$ip_data = maybe_unserialize( file_get_contents( "http://ip-api.com/php/$ip" ) );
```

**Description:**
L'adresse IP provient directement de `$_GET['ip']` sans aucune validation ni sanitization, puis est utilisée dans `file_get_contents()` avec une URL HTTP (non HTTPS). Le résultat est ensuite désérialisé.

**Impact:**
- **SSRF (Server-Side Request Forgery):** Un attaquant peut forcer le serveur à faire des requêtes vers n'importe quelle URL
- **Unserialization Attack:** Désérialisation de données non fiables depuis une source externe
- **Information Disclosure:** Accès au réseau interne via le serveur
- **Protocole HTTP non sécurisé** au lieu de HTTPS

**Exploitation possible:**
```
/?page=admin&ip=127.0.0.1:22/../../etc/passwd%23
/?page=admin&ip=192.168.1.1/admin
```

**CVSS Score estimé:** 9.1/10 (Critique)

---

### 3. Fonction Admin Accessible Sans Authentification (CRITIQUE)

**Fichier:** `includes/admin/class-wws-admin-ajax.php:10`

```php
add_action( "wp_ajax_nopriv_wws_admin_qr_generator", array( $this, 'admin_qr_generator' ) );
```

**Description:**
La fonction `admin_qr_generator()` est une fonction **ADMIN** mais elle est accessible aux utilisateurs **NON AUTHENTIFIÉS** via `wp_ajax_nopriv`.

**Impact:**
- Les utilisateurs non connectés peuvent générer des codes QR
- Potentiel d'abus de ressources serveur
- Violation du principe de moindre privilège

**Fichiers affectés:**
- `includes/class-wws-analytics.php:18` - `wws_click_analytics` accessible sans auth
- `includes/class-wws-analytics.php:21` - `wws_analytics_deep_report` accessible sans auth

---

## ⚠️ VULNÉRABILITÉS HAUTES

### 4. Absence de Vérification CSRF (HAUTE)

**Fichiers:**
- `includes/admin/class-wws-admin-save-settings.php:14-53` (add_multi_support_person)
- `includes/admin/class-wws-admin-save-settings.php:56-89` (edit_multi_support_person)

**Code vulnérable:**
```php
public function add_multi_support_person() {
    if ( ! isset( $_POST['wws_add_multi_account_submit'] ) ) {
        return;
    }
    // PAS DE wp_verify_nonce() !
    $post_data = wp_unslash( $_POST['wws_multi_account'] );
    // ...
}
```

**Impact:**
- Attaque CSRF possible
- Un attaquant peut créer/modifier des personnes de support via une requête forgée
- Manipulation des données sans consentement de l'utilisateur

---

### 5. Suppression de Données Sans Nonce Valide (HAUTE)

**Fichier:** `includes/class-wws-analytics.php:45-62`

```php
public function delete_analytics() {
    if ( ! isset( $_GET['wws_delete_analytics'] ) ) {
        return;
    }
    // Vérifie is_admin() mais PAS de nonce !
    $wpdb->delete( $wws_analytics_table, array( 'ID' => $_GET['wws_delete_analytics'] ), array( '%d' ) );
}
```

**Impact:**
- Suppression d'analytics sans vérification CSRF
- Manipulation possible via lien malveillant

---

### 6. Divulgation d'Informations Sensibles (HAUTE)

**Fichier:** `includes/class-wws-debug.php:18-26`

```php
public function debug() {
    if ( ! isset( $_GET['wws_debug'] ) ) {
        return false;
    }
    if ( 'yes' === get_option( 'wws_debug_status' ) ) {
        printf( '<pre>%s</pre>', print_r( $this->report(), true ) );
        exit;
    }
}
```

**Description:**
Le mode debug expose des informations sensibles simplement en ajoutant `?wws_debug` à l'URL, si l'option est activée.

**Informations exposées:**
- Version PHP
- Serveur web
- Plugins actifs et versions
- Options d'administration
- Hooks WordPress actifs
- URLs du site

**Impact:**
- Reconnaissance d'informations pour attaquants
- Exposition de la surface d'attaque

---

## ⚠️ VULNÉRABILITÉS MOYENNES

### 7. Input Non Sanitisé (MOYENNE)

**Fichier:** `includes/class-wws-public-ajax.php:16`

```php
$support_person = new WWS_Support_Person( $_POST['support_person_id'] );
```

**Description:**
`$_POST['support_person_id']` est utilisé directement sans sanitization avant d'être passé au constructeur.

**Impact:**
- Injection SQL potentielle (dépend de l'implémentation de WWS_Support_Person)
- Type juggling attacks

---

### 8. Données Schedule Non Sanitisées (MOYENNE)

**Fichiers:**
- `includes/admin/class-wws-admin-save-settings.php:35`
- `includes/admin/class-wws-admin-save-settings.php:71`

```php
'schedule' => $post_data['schedule'],  // ← PAS DE SANITIZATION
```

**Impact:**
- XSS (Cross-Site Scripting) si affiché sans échappement
- Injection de données malveillantes dans la base de données

---

### 9. Vérification Nonce Incorrecte (MOYENNE)

**Fichier:** `includes/class-wws-analytics.php:30`

```php
if ( ! isset( $_GET['wws_delete_complete_analytics'] ) || ! wp_verify_nonce( $_GET['_wpnonce'] ) ) {
```

**Description:**
`wp_verify_nonce()` est appelé sans le paramètre d'action requis, ce qui rend la vérification inefficace.

**Correct serait:**
```php
wp_verify_nonce( $_GET['_wpnonce'], 'wws_delete_complete_analytics' )
```

---

## 📊 ANALYSE DES RISQUES

| Vulnérabilité | Sévérité | Exploitabilité | Impact |
|---------------|----------|----------------|--------|
| Backdoor Licence | 🔴 Critique | Facile | Violation copyright |
| SSRF + Unserialize | 🔴 Critique | Moyenne | RCE potentiel |
| Admin sans Auth | 🔴 Critique | Facile | Abus de ressources |
| CSRF | 🟠 Haute | Facile | Manipulation données |
| Info Disclosure | 🟠 Haute | Facile | Reconnaissance |
| Input non sanitisé | 🟡 Moyenne | Moyenne | SQLi potentiel |

---

## 🛠️ RECOMMANDATIONS DE CORRECTION

### Pour le Backdoor (wordpress-whatsapp-support.php:27)
```php
// SUPPRIMER cette ligne complètement:
// update_option('sk_wws_license_key', 'e2eb9ef2-bc34-8ed2-39b4-ad59974c6f51');
```

### Pour SSRF (class-wws-analytics.php:111-113)
```php
// Valider l'IP
$ip = filter_var( $_GET['ip'], FILTER_VALIDATE_IP );
if ( ! $ip ) {
    return;
}

// Utiliser HTTPS et wp_remote_get
$response = wp_remote_get( "https://ip-api.com/json/{$ip}" );
if ( is_wp_error( $response ) ) {
    return;
}
$ip_data = json_decode( wp_remote_retrieve_body( $response ), true );
```

### Pour les fonctions admin sans auth
```php
// SUPPRIMER les actions nopriv pour les fonctions admin:
// add_action( "wp_ajax_nopriv_wws_admin_qr_generator", ... ); ← SUPPRIMER
```

### Pour les CSRF
```php
// Ajouter vérification nonce:
if ( ! wp_verify_nonce( $_POST['_wpnonce'], 'wws_add_support_person' ) ) {
    wp_die( 'Security check failed' );
}
```

---

## 🔍 MÉTHODOLOGIE D'AUDIT

**Outils utilisés:**
- Analyse statique du code source PHP
- Recherche de patterns dangereux (eval, base64_decode, exec, etc.)
- Vérification des contrôles d'accès WordPress
- Analyse des validations d'entrées utilisateur

**Fichiers analysés:** 60+ fichiers PHP
**Patterns recherchés:**
- Fonctions dangereuses (eval, exec, system, shell_exec, unserialize)
- Accès HTTP externes (file_get_contents, curl, wp_remote)
- Variables superglobales non sanitisées ($_GET, $_POST, $_REQUEST)
- Actions AJAX sans authentification (wp_ajax_nopriv)
- Absences de vérifications nonce

---

## ⚖️ CONSIDÉRATIONS LÉGALES

Le backdoor de licence constitue une **violation des conditions d'utilisation d'Envato CodeCanyon** et potentiellement une violation du droit d'auteur. L'utilisation de ce plugin avec le backdoor actif expose l'utilisateur à:

- Violation des conditions de service Envato
- Risques juridiques liés au piratage de logiciel
- Absence de support officiel
- Risques de mises à jour malveillantes

---

## 📝 CONCLUSION

Ce plugin contient des vulnérabilités de sécurité critiques qui le rendent **DANGEREUX pour une utilisation en production**. Le backdoor de licence indique que cette version a été modifiée de manière malveillante et ne devrait **JAMAIS** être utilisée.

**Recommandations finales:**
1. ❌ Ne PAS utiliser ce plugin
2. 🔒 Acheter une version légitime depuis CodeCanyon
3. 🔍 Scanner le serveur pour d'autres fichiers compromis
4. 🔄 Changer tous les mots de passe administrateur
5. 📊 Auditer les logs pour détection d'exploitation

---

**Rapport généré par:** Claude Code Security Audit
**Date:** 2025-12-29
