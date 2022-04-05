[Accueil](https://github.com/Harsisis/FroggyBunny/wiki)

# Titre

## Section

```csharp
void PlayNextSong()
    {
        musicIndex = (musicIndex + 1) % playlist.Length;
        audioSource.clip = playlist[musicIndex];
        audioSource.Play();
    }
``` 

## Section

* Projet
* Unity
* Froggy
* Bunny