L'intero sistema di Networking si basa sulla libreria Open Source Hazel:

[https://github.com/DarkRiftNetworking/Hazel-Networking](https://github.com/DarkRiftNetworking/Hazel-Networking)

Hazel permette di costruire una connessione TCP, UDP e RUDP.

L'architettura di comunicazione è Client-Server con un unico Server Centrale ed N Client connessi al Server.

Tramite il sistema di serializzazione FlatBuffer i dati vengono convertiti in Array of Byte e spediti al o ricevuti dal Server. 

Link FlatBuffer: [https://exiin.com/blog/flatbuffers-for-unity-sample-code/](https://exiin.com/blog/flatbuffers-for-unity-sample-code/)

Link UnityMainThreadDispatcher:[https://github.com/PimDeWitte/UnityMainThreadDispatcher](https://github.com/PimDeWitte/UnityMainThreadDispatcher)

**Lato Client in Unity** abbiamo:

Nello Hierarchy:

- GameManagerStart (GameObject Vuoto) che contiene NetworkManager
- UnityMainThreadDispatcher

Vedi codice: *NetworkManager.cs*

Il *NetworkManager* è un Singleton modificata con *DontDestroyOnLoad* in modo di poter avere lo stesso oggetto tra più "Scene". All’avvio dell’Applicazione, viene chiamato lo *NetworkManager.Start()* che, provvede tramite la semplice libreria INIParser, a leggere l’IP del Server a cui collegarsi sul file .ini presente in Application.Data. Viene quindi lanciata la funzione *NetworkManager.StartClient(string) *che ha il compito di aprire la connessione e di attivare i due Handle principali per gli eventi di ricezione dei messaggi e disconnessione dal Server (NetworkManager.HandleDataFromServer(object, Hazel.DataReceivedEventArgs) e NetworkManager.HandleServerDisconnect(object, Hazel.DisconnectedEventArgs)).

I messaggi sono sempre formati da un primo byte (che indica la tipologia di indirizzamento del messaggio (SENDTOALL = 0, SENDTOOTHER = 1, SENDTOSERVER = 2) e dalla serializzazione dei dati in Byte Array fatta dalla libreria FlatBuffer. I messaggi sono comunque di due tipologie: quelli indirizzati agli altri client e quelli punto-punto Server-Client o Client-Server. Alla ricezione di un messaggio viene chiamata la funzione *NetworkManager.ReceiveMessage(byte[])* che elimina il primo byte e lo interpreta. Il resto dei ByteArray viene de-serializzato e passato in brodcast a tutti i GameObject in game. Passando la funzione lo string dell’identificatore univoco dell’oggetto si potrà far aggiornare solo e soltanto gli oggetti corretti. Non potendo in ogni caso il Network Thread agire sui GameObject viene invocato un UnityMainThreadDispatcher che permette di effettuare le relative modifiche Trasform.Position e Trasform.Rotation al corretto GameObject.

Essendo NetworkManager un Singleton i diversi GameObject presenti in Scene possono invocare l’Instance ed accedere al metodo di invio dei dati: *NetworkManager.SendMessage(NetworkManager.SendType, NetworkManager.PacketId, ushort, string, bool, UnityEngine.Vector3, UnityEngine.Quaternion).* Questo permette, ad esempio, al GameObject del proprio Avatar in game di trasferire ad ogni Update Position e Rotation oltre uno string che identifica univocamente l’oggetto. Se il GameObject è una mesh in game allora verrà trasmessa un numero ushort che lo identifica univocamente nel gioco (La stringa relativa è empty, gli oggetti possibili sono quindi al massimo 65535). Se invece si tratta di un GameObject Player questo viene identificato dal codice UID assegnato dal Server e come numero si sceglie di Default 0. Tre sono i componenti dell’Avatar che vengono costantemente trasmessi (se la loro posizione e rotazione supera una soglia, `<UID>_HEAD` relativo alla testa dell’avatar, per ora rappresentato da un cubo bianco, `<UID>_LHAND` mano sinistra, sfera bianca, `<UID>_RHAND` mano destra, altra sfera bianca. Lo script AvatarCameraRigSync.cs sfruttando alcune funzioni di VRTK permette di associare e tenere sincronizzati i due controller e la testa dell’Avatar associandoli al Rig utilizzato dal client (sia esso OculusVR, HTC Vive od anche il VRSimulatorCameraRig). Questi dati vengono ripetuti per ogni Utente collegato.

Qui scripts sono:

* *NetworkObject.cs* (Script da aggiungere agli Oggetti in Game per la comunicazione del loro spostamento a tutti gli utenti collegati)
* *NetworkPlayer.cs* (Script nel Prefab PlayerAvatar creato da Instantiate per ogni utente collegato)
* *NetworkPlayerVRME.cs* (Script nel GameObject PlayerAvatarVRME che trasferisce al server Posizione e Rotazione dei tre componenti dell’Avatar, uno script per ogni oggetto)
* *AvatarCameraRigSync.cs* (Script nel GameObject PlayerAvatarVRME che associa, usando VRTK, un GameObject composto con il Rig scelto dall’utente)

**_Schema generale di funzionamento_**

Appena collegato il Client chiede al Server (tramite comando LOGIN di tipo `MESSAGE_SERVER`) il proprio UID. Il server risponde con l’UID creato al Client e lo aggiunge alla propria lista di utenti collegati. A questo punto viene lanciato dall’utente collegato un comando di `PLAYER_JOIN` (SENDTOOTHER) a cui poi i singoli utenti rispondono con un `PLAYER_SPAWN` (SENDTOOTHER). Questo meccanismo si ripete ogni volta un utente/client si aggiunge al Server. L’aggiornamento sullo spostamento degli oggetti avviene tramite il comando `OBJECT_MOVE` e quello dei diversi Player tramite `PLAYER_MOVE`.

Metodi della Classe Singleton NetworkManager:

NetworkManager.Awake()

NetworkManager.HandleDataFromServer(object, Hazel.DataReceivedEventArgs)

NetworkManager.HandleServerDisconnect(object, Hazel.DisconnectedEventArgs)

NetworkManager.OnApplicationQuit()

NetworkManager.OnDestroy()

NetworkManager.ReceiveMessage(byte[])

NetworkManager.SendMessage(NetworkManager.SendType, NetworkManager.PacketId, ushort, string, bool, 
UnityEngine.Vector3, UnityEngine.Quaternion) 

NetworkManager.SendMessageToServer(NetworkManager.CommandType)

NetworkManager.SetUIDInMainThread(string)

NetworkManager.SpawnPlayerInMainThread(UnityEngine.Vector3, UnityEngine.Quaternion, string) 

NetworkManager.Start()

NetworkManager.StartClient(string)

NetworkManager.StringToVector3(string) 

NetworkManager.Update() 

NetworkManager.Vector3FromString(string)

NetworkManager.Vector3ToString(UnityEngine.Vector3)

Le combinazioni di invio possono essere:

    public enum SendType: byte

    {

        SENDTOALL = 0,
        SENDTOOTHER = 1,
        SENDTOSERVER = 2,
        SENDTOUID = 3 //Questa non è attualmente implementata

    }

    */// <summary>*
    */// Packet identifier.*
    */// </summary>*

    public enum PacketId: sbyte {

        PLAYER_JOIN = 0,
        OBJECT_MOVE = 1,
        PLAYER_SPAWN = 2,
        OBJECT_SPAWN = 3,
        PLAYER_MOVE = 4,
        MESSAGE_SERVER = 5

    }

    */// <summary>*
    */// Command type.*
    */// </summary>*

    public enum CommandType : sbyte

    {

        LOGIN = 0,
        DISCONNECTEDCLIENT = 1

    }

**Lato Server**:

[https://github.com/Vytek/HazelTest/tree/master/HazelUDPTestSuperServer](https://github.com/Vytek/HazelTest/tree/master/HazelUDPTestSuperServer)

L’intero Server si basa sul paradigma Producer-Consumer. Per Producer si intende l’insieme di messaggi ricevuti dal Thread Hazel, il Consumer si occupa dell’interpretazione dei messaggi ricevuti verificando il primo Byte del messaggio ricevuto per scegliere a chi inviare quanto ricevuto. Quasi sempre il Server fa da semplice relay dei messaggi verso gli altri Client, tranne ovviamente i messaggi di tipo SENDTOSERVER a cui si risponde solo e soltato al Client che lo ha inviato. Viene creata in memoria un oggetto List che contiene al proprio interno un Struct con UID creato casualmente e l’oggetto Connection per la comunicazione con i diversi Client. Tutte le comunicazioni di tipo `MESSAGE_SERVER` sono di tipo RUDP (Reliable UDP). Tutte le comunicazioni sugli spostamenti `OBJECT_MOVE`, `PLAYER_MOVE` avvengono in UDP.

Il funzionamento del Server è speculare a quello dei Client. Alla ricezione di un message questo viene inserito in una SharedQueue (unica coda dichiarata Thread Safe), subito dopo viene lanciato un ThreadPool sulla funzione che verifica gli elementi della coda e si controlla, per il singolo messaggi,o cosa fare. I messaggi di disconnessione inviati in Broadcast a tutti Client vengono eseguiti all’attivazione dell’evento di disconnessione nel Thread principale cancellando dalla List in memoria l’utente che si è appena disconnesso. L’utilizzo della CPU è ovviamente molto alto, ma si è preferito utilizzare tutte le risorse di sistema per avere un sistema quanto più possibile in tempo reale.

E’ possibile lanciare l’applicazione console che fa da Daemon/Servizio sia utilizzando Mono che il .NET Runtime di Microsoft. Per "uccidere" l’applicazione basta premere la combinazione “CTRL-C” nella console utilizzata.