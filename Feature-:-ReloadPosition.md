# ReloadPositions :arrows_counterclockwise:

## Description

Ce script à pour but de remettre à leur positions initiales les éléments qui doivent l'être lors de la mort du joueur afin d'éviter le Soft Lock.

## Utilisation

Très simple d'utilisation, il suffit que vous preniez n'importe quel objet qui servira de parent et de lui donner le Tag "ReloadPositions". Ensuite, tous les enfants de cet objet seront automatiquement remis à leur position initiale à la mort du joueur. 

![reloadPosition](https://user-images.githubusercontent.com/44612207/164236093-829e3a78-e31b-461c-ab2b-69fc3950eec9.png)

:warning: Tous les éléments enfants ne doivent pas être eux même les parents d'autres éléments. 

## Fonctionnement 

Lorsque le jeu est lancé, un "DataTable" est créé avec leur noms dans la colonne "Name", leur positions Y dans la colonne "PositionY" et leur positions X dans la colonne "PositionX". 

Il ne reste plus qu'à appeler le getter "getNamesAndPositions" de l'instance pour obtenir cette liste et l'utiliser.

``` C# 
using System.Collections.Generic;
using System.Data;
using UnityEngine;

public class ReloadPosition : MonoBehaviour
{
    private List<GameObject> gameObjectsChildList = new List<GameObject>();
    private List<float> gameObjectsPositionsX = new List<float>();
    private List<float> gameObjectsPositionsY = new List<float>();
    private GameObject[] gameObjectsParentList;
    private DataTable NamesAndPositions = new DataTable();
    public DataTable getNamesAndPositions { get => NamesAndPositions;}

    private void Start()
    {
        gameObjectsParentList = GameObject.FindGameObjectsWithTag("ReloadPositionParent");
        NamesAndPositions.Columns.Add("Name", typeof(string));
        NamesAndPositions.Columns.Add("PositionX", typeof(float));
        NamesAndPositions.Columns.Add("PositionY", typeof(float));

        foreach (GameObject GameObjectChilds in gameObjectsParentList)
        {
            for (int i = 0; i < GameObjectChilds.transform.childCount; i++)
            {
                gameObjectsChildList.Add(GameObjectChilds.transform.GetChild(i).gameObject);
                gameObjectsPositionsX.Add(GameObjectChilds.transform.GetChild(i).transform.position.x);
                gameObjectsPositionsY.Add(GameObjectChilds.transform.GetChild(i).transform.position.y);
            }
        }

        for (var i = 0; i < gameObjectsChildList.Count; i++)
        {
            NamesAndPositions.Rows.Add((new object[] { gameObjectsChildList[i].name, gameObjectsPositionsX[i], gameObjectsPositionsY[i] }));
        }
    }
}
```

## Exemple d'utilisation 

``` C# 
ReloadPosition = GameObject.Find("GameManager").GetComponent<ReloadPosition>();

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

```