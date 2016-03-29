## DISEÑO BASE DE DATOS (COLLECTIONS)

### Colecciones: 
* Records
* Documents
* Channels
* Lessons
* Sections
* Conversations
* Tags
* Relations
* Requests
* UsersEnrolled
* Users
* Comments
* Notifications
* Messages
* ConversationAlerts

### Records

```javascript
   var record = {
        _id: //idMongo,
        author: //idUser,
        title: //no único,
        description: //(opcional), 
        RC: [{},...], //Funciones de reproducción sobre el editor
        createAt: //fechaCreación,
        docs_count: //contador de documentos,
        votes_count: //contador de votos,
        replies_count: //contador de respuestas,
        comments_count: //contador de comentarios,
        channel_id: //canal al que pertenece,
        lesson_id: //lección a la que pertenece,
        section_id: //sección a la que pertenece dentro de una lección,
        order: //orden dentro de la lista de reproducción de la sección a la que pertenece.
        tags: [{},...], //etiquetas,
        ready: //(boolean) para conocer la disponibilidad del record.
        img: //imagen miniatura,
        duration: //duración en milisegundos de la grabación.
        isReply: //(boolean) indica si se trata de una respuesta a otro record.
        parent_id: //idMongo del record al que responde.
        track: //{_id: 'id del track en SoundCloud', link: 'link SoundCloud'}
    }; 


    //El campo RC del record será un array de objetos. Estos objetos pueden ser: 

    var obj1 = {
         time: //marca de tiempo en ms,
         toDo: //function in string a aplicar en ese momento de la reproducción
    };

    var obj1 = {
         time: ...,
         arg: //argumento para la function toDo,
         toDo: ...,
    };

    var obj2 = {
         time: ...,
         arg: ...,
         toDo: ...,
         type: //tipo de acción (solo para cambios sobre el documento: cambio de documento o de visualizacion).
    };
```

### Channels 

```javascript
    var channel = {
        _id: //idMongo,
        author: //id_user,
        title: //único,
        banner: //url img banner,
        img: //url img miniatura,
        description: //(opcional), 
        tags: //etiquetas [{name: //nombre etiqueta}],
        createAt: //fechaCreación,
        votes_count: //contador para los votos,
        records_count: //contador para los records,
        comments_count: //contador para los comentarios,
        users_count: //contador para los usuarios que se subscriban
    }; 
```

### Lessons 

```javascript
    var lesson = {
        _id: //idMongo,
        author: //id_user,
        title: //único,
        img: //url img miniatura,
        description: //(opcional), 
        tags: //etiquetas [{name: //nombre etiqueta}],
        createAt: //fechaCreación,
        votes_count: //contador para los votos,
        sections_count: //contador para las secciones,
        comments_count: //contador para los comentarios,
        users_count: //contador para los usuarios que se apunten
    }; 
```

### Sections 

```javascript
    var section = {
        _id: //idMongo,
        title: //único,
        createAt: //fechaCreación,
        records_count: //contador para los records,
        lesson_id: //id de la lección a la que pertenece.
        order: //orden de la sección.
    }; 
```

### Conversations 

```javascript
    var conversation = {
        _id: //idMongo,
        subject: //asunto de la conversación,
        author: //líder de la conversación.
        last_modified: //fecha de ultima modificación (cada vez que se inserta un mensaje),
        members: //[{},...], array de miembros,
        members_count: //contador para los miembros,
        messages_count: //contador para los mensajes
    }; 

    //El campo members es un array de objetos de esta forma:

    var member = {
        _id: //id_user,
        startDate: //esta fecha sirve como fecha inicial para filtrar los mensajes que aparecen en la 
                   //conversación a un determinado miembro. Será la fecha al añadirlo a la conversación 
                   // o la de borrado de mensajes,
        bg_img: //fondo de la conversación para un determinado miembro.
    };
```

### Documents

```javascript
    var doc = {
        _id: //idMongo,
        record: //record al que pertenecen,
        doc: {
             title: //titulo del documento (único para el record),
             theme: //tema del editor tras último cambio, 
             mode: //tema del editor tras el último cambio,
             value: //último estado del contenido del editor
        },
        start: //(boolean) (True)? comienzo grabación : se ha creado durante la grabación 
               //o es el estado final de otro inicial.
    };
```

### ConversationAlerts

```javascript

    var conversationAlert = {
        _id: //idMongo,
        user_id: //usuario al que se le muestra la alerta,
        conversation_id: //id de la conversación de la que procede,
        alertsAllow: //flag (boolean) si es true se muestran las alertas y si es false no.
        alerts_count: //contador de alertas
    };
```

### Documents

```javascript
    var doc = {
        _id: //idMongo,
        record: //record al que pertenecen,
        doc: {
             title: //titulo del documento (único para el record),
             theme: //tema del editor tras último cambio, 
             mode: //tema del editor tras el último cambio,
             value: //último estado del contenido del editor
        },
        start: //(boolean) (True)? comienzo grabación : se ha creado durante la grabación 
               //o es el estado final de otro inicial.
    };
```

### Relations

Las relaciones se traducen en contactos.

```javascript
    var relation = {
        _id: //idMongo,
        createdAt: //fecha creación,
        users: //[id_user_requested, id_user_applicant],
};
```

### Requests

```javascript
    var request = {
        _id: //idMongo,
        requested: //{id: id_user, delete: boolean},
        applicant: //{id: id_user, delete: boolean},
        status: //(string) 'pending', 'accepted', 'refused'
    };

    //el campo delete de cada usuario marca cuando una solicitud no debe mostrarse para ese usuario.
```

### Tags

```javascript
    var tag = {
        _id: //idMongo,
        name: //nombre para la etiqueta
    };
```

### Notifications

```javascript
    var notification = {
        _id: //idMongo,
        to: //id_user destinatario,
        from: //id_user origen,
        parentContext_id: //es el id de la lección, record o channel en el que se ha producido,
        urlParameters: //son los parámetros para construir el enlace al clickar sobre la notificación,
        type: //(string) 'channel', 'record', 'comment', etc,
        message: //(string) de contenido HTML
    };
```
### Users

```javascript
    var user = {
        _id: //idMongo,
        username: //nombre de usuario (único),
        avatar: //avatar del usuario,
        banner: //banner de la pagina de usuario,
        description: //descripción del usuario,
        status: //estado de conexión,
        ... //otros campos establecidos por meteor-accounts.
    };
```

### UsersEnrolled

```javascript
    var userEnrolled = {
        _id: //idMongo,
        contextId: //id del canal o de la lección a la que se han subscrito,
        user_id: //id del usuario
    };
```

### Notifications

```javascript
    var notification = {
        _id: //idMongo,
        userToNotify: //username,
        userGenerator: //username || unknown,
        message: ,
        ObjNotificated: {
             title: //puede ser titulo de un canal, titulo de un record,
             id: //canalId, recordId.
        }
    };

//el mensaje sería {{userGenerator}} + {{message}} + {{object}}

```