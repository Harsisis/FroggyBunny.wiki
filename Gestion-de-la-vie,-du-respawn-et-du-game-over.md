# Gestion de la vie, du respawn et du game over :green_heart:


***


## PlayerHealth 

### Description 

PlayerHealth est un script à rattacher directement au joueur et qui s'instancie au démarrage du jeu. 
Tout ce qui est lié à la barre de vie mais également à la mort et au respawn du joueur sont gérés directement dans ce dossier. 

**Ce script centralise donc tous les éléments liés aux dégâts, au respawn et à la mort du joueur.**

### Scripts dépendants d'une instance de PlayerHealth 
* DeathZone 

### GameObjects dépendants d'une instance de PlayerHealth 
* Player

### Scripts utilisés dans PlayerHealth
* GameOverManager
* ReloadPositions
* Zoom
* FadeSystem
* ResetOnDeath

### Utilisation 

* Lors de l'appui sur la touche "h", le joueur est tué instantanément. Ceci est une sécurité supplémentaire contre le Soft Lock. 
* Le maximum de PV attribué au joueur est de 100. 
* Quand un ennemi touche le joueur, il doit donc faire baisser directement l'instance de PlayerHealth.healthBar via la méthode "TakeDamage" prenant comme propriété un entier représentant les dégâts subis.
* La méthode "Die()" tue le joueur. Si l'attribut "showMenu" est égal à "True", alors le menu s'affiche. Sinon, il faut lancer la méthode "Respawn()". 
* La méthode "Respawn()" fait de nombreuses manipulations : 
  * Elle remonte la barre de vie à 100.
  * Elle remet les éléments de "ReloadPositions" à leurs places initiales.
  * Elle remet les GameObjects ayant le tag "resetOnDeath" à leur état initial 
  * Elle ajuste le zoom au niveau initial
  * Elle remet en place la physique du joueur. 
* La méthode TakeDamage tue le joueur et le fait respawn si sa barre de vie est inférieure ou égale à zéro. Sinon, elle fait perdre de la vie et donne une période d'invincibilité au joueur. 
* HealPlayer fonctionne comme TakeDamage mais pour récupérer de la vie. 
* DieAndRespawnWithoutMenu est une méthode simple permettant de lancer la méthode "Die()" et "Respawn()" et de créer un temps d'attente entre les deux (IEnumerator). 

### Code complet

``` C# 
using UnityEngine;
using System.Collections;
using System.Data;

public class PlayerHealth : MonoBehaviour
{
    public int maxHealth = 100;
    public int currentHealth;
    public bool isInvincible = false;
    public SpriteRenderer graphics;
    public float invinciblityFlashDelay = 0.1f;
    public HealthBar healthBar;
    public float invicibilityTimeAfterHit = 1f;
    public bool showMenu = true;
    public static PlayerHealth instance;

    private Transform playerSpawn;
    private Animator fadeSystem;
    private ReloadPosition ReloadPosition;
    private GameObject[] resetOnDeath;
    private float initialZoom;
    private GameObject Player;

    private void Awake()
    {
        if (instance != null)
        {
            Debug.LogWarning("Il y a plus d'une instance de PlayerHealth dans la sc�ne");
            return;
        }

        instance = this;

        playerSpawn = GameObject.FindGameObjectWithTag("PlayerSpawn").transform;
        fadeSystem = GameObject.FindGameObjectWithTag("FadeSystem").GetComponent<Animator>();
        ReloadPosition = GameObject.Find("GameManager").GetComponent<ReloadPosition>();
        resetOnDeath = GameObject.FindGameObjectsWithTag("ResetOnDeath");
        initialZoom = GameObject.FindGameObjectWithTag("ResetOnDeath").GetComponent<Zoom>().getTargetOrtho;
        Player = GameObject.Find("Player");
    }

    void Start()
    {
        currentHealth = maxHealth;
        healthBar.SetHealth(currentHealth);
    }
   
    void Update()
    {
        if(Input.GetKeyDown(KeyCode.H))
        {
            TakeDamage(100);
        }
    }

    public void HealPlayer(int amount)
    {
        if((currentHealth + amount) > maxHealth)
        {
            currentHealth = maxHealth;
        }
        else
        {
            currentHealth += amount;
        }
        
        healthBar.SetHealth(currentHealth);
    }

    public void TakeDamage(int damage)
    {
        if (!isInvincible) 
        {
            currentHealth -= damage;
            healthBar.SetHealth(currentHealth);

            //Verifier si le joueur est toujours vivant
            if(currentHealth <=0)
            {
                showMenu = false;
                StartCoroutine(DieAndRespawnWithoutMenu());
                showMenu = true;
                return;
            }

            isInvincible = true;
            StartCoroutine(HandleInvincibilityDelay());
            StartCoroutine(InvincibilityFlash());
        }       
    }

    public IEnumerator DieAndRespawnWithoutMenu()
    {
        showMenu = false;
        Die();
        yield return new WaitForSeconds(0.6f);
        Respawn();
        showMenu = true;
    }

    public void Die()
    {
        Mouvement.instance.enabled = false;
        Mouvement.instance.animator.SetTrigger("Die");
        Mouvement.instance.rb.bodyType = RigidbodyType2D.Static;
        Mouvement.instance.playerCollider.enabled = false;
        if (showMenu)
        {
            GameOverManager.instance.OnPlayerDeath();
        }

    }

    public void Respawn()
    {
        currentHealth = maxHealth;
        healthBar.SetHealth(currentHealth);
        Mouvement.instance.animator.SetTrigger("Respawn");

        // Remise de la position sur le dernier respawn

        Player.transform.position = playerSpawn.position;

        // Reset de la position des éléments susceptibles de générer un softlock

        foreach (DataRow dr in ReloadPosition.getNamesAndPositions.Rows)
        {
            GameObject itemToPosition = GameObject.Find(dr["Name"].ToString());
            itemToPosition.TryGetComponent<Rigidbody2D>(out var rigidbody);

            if (rigidbody != null)
            {
                rigidbody.velocity = new Vector2(0, 0);
            }
            float posX = (float)dr["PositionX"];
            float posY = (float)dr["PositionY"];

            Vector2 position = new Vector2(posX, posY);
            itemToPosition.transform.position = position;
        }

        // Reset des élément possédant un Toogle et devant être remis à l'état initial

        foreach(GameObject toReset in resetOnDeath)
        {
            toReset.TryGetComponent<Zoom>(out Zoom zoom);

            if (zoom != null)
            {
                zoom.toogleAccessor = false;
                zoom = null;
            }
        }

        // Reset camera 

        Camera.main.orthographicSize = initialZoom;

        // Remise en place des physiques du jeu

        Mouvement.instance.playerCollider.enabled = true;
        Mouvement.instance.enabled = true;
        Mouvement.instance.rb.bodyType = RigidbodyType2D.Dynamic;
    }

    public IEnumerator InvincibilityFlash()
    {
        while(isInvincible)
        {
            graphics.color = new Color(1f, 1f, 1f, 0f);
            yield return new WaitForSeconds(invinciblityFlashDelay);
            graphics.color = new Color(1f, 1f, 1f, 1f);
            yield return new WaitForSeconds(invinciblityFlashDelay);
        }
    }
    public IEnumerator HandleInvincibilityDelay()
    {
        yield return new WaitForSeconds(invicibilityTimeAfterHit);
        isInvincible = false;
    }
}
```


***


## GameOverManager

### Description 

Contient les méthodes liés au menu de Game Over. Il faut appeler ses méthodes via son instance, faite automatiquement au lancement du jeu. Le script se rattache à l'objet GameManager. 

### Utilisation

* OnPlayerDeath est une méthode permettant de faire apparaître le menu après le Game Over. Il détruit complétement la session, il est donc à utiliser lorsque le joueur doit recommencer le niveau depuis le début. 
* La méthode RetryButton permet de recommencer le niveau en cours. 
* MainMenuButton() permet de retourner au menu principal. A partir de là, le joueur recommencera forcément au niveau 1.
* QuitButton est la méthode permettant de quitter l'application. 

### Code complet 

``` C# 
using System.Collections;
using UnityEngine.SceneManagement;
using UnityEngine;

public class GameOverManager : MonoBehaviour
{
    public GameObject gameOverUI;

    public static GameOverManager instance;

    private void Awake()
    {
        if (instance != null)
        {
            Debug.LogWarning("Il y a plus d'une instance de GameOverManager dans la scène");
            return;
        }

        instance = this;
    }

    public void OnPlayerDeath()
    {
        if(CurrentSceneManager.instance.isPlayerPresentByDefault)
        {
            DontDestroyOnLoadScene.instance.RemoveFromDontDestroyOnLoad();
        }

        StartCoroutine(DelayBeforeMenuAppears());
    }

    public IEnumerator DelayBeforeMenuAppears()
    {
        yield return new WaitForSeconds(0.8f);
        gameOverUI.SetActive(true);
    }

    public void RetryButton()
    {
        SceneManager.LoadScene(SceneManager.GetActiveScene().buildIndex);
        PlayerHealth.instance.Respawn();
        gameOverUI.SetActive(false);
    }

    public void MainMenuButton()
    {
        DontDestroyOnLoadScene.instance.RemoveFromDontDestroyOnLoad();
        SceneManager.LoadScene("Menu");
    }

    public void QuitButton()
    {
        Application.Quit();
    }
}
```

***


## DeathZone 

### Description 
Lance simplement la méthode DieAndRespawnWithoutMenu() de l'instance de PlayerHealth lorsque le joueur touche une Death Zone. Le script doit être rattaché à la zone de trigger. 

### Code complet 

```C# 
using UnityEngine;

public class DeathZone : MonoBehaviour
{
    private PlayerHealth PlayerHealthInstance;

    private void Awake()
    {
        PlayerHealthInstance = GameObject.FindGameObjectWithTag("Player").GetComponent<PlayerHealth>();
    }

    private void OnTriggerEnter2D(Collider2D collision)
    {
        if(collision.CompareTag("Player"))
        {
            StartCoroutine(PlayerHealthInstance.DieAndRespawnWithoutMenu());
        }
    }
}
```