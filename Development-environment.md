Tips for setting up the project
- [STRUCTURE](#structure)
- [DOCKER: MONGO AND MONGO EXPRESS](docker-mongo-and-mongo-express)
- [VSCODE CUSTOM DEVELOPMENT](vscode-custom-development)
<br><br>
![Screenshot](/AdrianoLG/ironhand3-server/raw/main/.readme/screenshot.png)
<br><br><br>
## Structure
Structure of [ folders ] and `files`

[ **ironhand** ]
- [ .vscode ]
  - [`extensions.json`](#vscode-custom-development)
  - [`settings.json`](#vscode-custom-development)
  - [`tasks.json`](#vscode-custom-development)
- [ back ]
  - _This repository_
- [ db ]
  - [`docker-compose.yml`](#docker-mongo-and-mongo-express)
- [ front ]
  - [Frontend repository](https://github.com/AdrianoLG/ironhand3-client)

## Docker: Mongo and Mongo Express

`docker-compose.yml`

Replace [USERNAME] and [PASSWORD] for your own ones

```  
version: '3.5'

services:
  mongo:
    image: mongo:latest
    container_name: ih3-mongo
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: [USERNAME]
      MONGO_INITDB_ROOT_PASSWORD: [PASSWORD]
    ports:
      - '27017:27017'
    networks:
      - MONGO
    volumes:
      - type: volume
        source: MONGO_DATA
        target: /data/db
      - type: volume
        source: MONGO_CONFIG
        target: /data/configdb
  mongo-express:
    image: mongo-express:latest
    container_name: ih3-mongo-express
    restart: always
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: [USERNAME]
      ME_CONFIG_MONGODB_ADMINPASSWORD: [PASSWORD]
      ME_CONFIG_BASICAUTH_USERNAME: [USERNAME]
      ME_CONFIG_BASICAUTH_PASSWORD: [PASSWORD]
      ME_CONFIG_MONGODB_SERVER: mongo
      ME_CONFIG_MONGODB_PORT: 27017
    ports:
      - '8081:8081'
    networks:
      - MONGO
    depends_on:
      - mongo

networks:
  MONGO:
    name: MONGO

volumes:
  MONGO_DATA:
    name: MONGO_DATA
  MONGO_CONFIG:
    name: MONGO_CONFIG`
```

## VSCode custom development
`extensions.json`<br>
Changes the folder colors (and the files and folders inside)
```
{
  "recommendations": ["VisbyDev.folder-path-color"]
}
```

`settings.json`<br>
Customizes the folders with the recommended extension with symbols and colors
```
{
  "folder-path-color.folders": [
    { "path": "db", "symbol": "▫️", "tooltip": "Database", "color": "custom1" },
    {
      "path": "back",
      "symbol": "🔹",
      "tooltip": "Backend",
      "color": "custom2"
    },
    {
      "path": "front",
      "symbol": "🔸",
      "tooltip": "Frontend",
      "color": "custom3"
    }
  ],
  "workbench.colorCustomizations": {
    "folderPathColor.custom1": "#fbffd4",
    "folderPathColor.custom2": "#c1d6fa",
    "folderPathColor.custom3": "#ffbbbb"
  }
}
```

`tasks.json`<br>
Gets inside each main folder and starts the different commands for starting the development environment in 3 different terminals with different colors

```
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "DB",
      "type": "shell",
      "command": "cd db && docker-compose up",
      "presentation": {
        "showReuseMessage": false
      },
      "hide": true,
      "icon": {
        "id": "database",
        "color": "terminal.ansiYellow"
      },
      "isBackground": true
    },
    {
      "label": "Backend",
      "type": "shell",
      "command": "cd ./back && npm run dev",
      "hide": true,
      "icon": {
        "id": "server",
        "color": "terminal.ansiBlue"
      },
      "isBackground": true
    },
    {
      "label": "Frontend",
      "type": "shell",
      "command": "cd ./front && npm run dev",
      "presentation": {
        "focus": true
      },
      "hide": true,
      "icon": {
        "id": "globe",
        "color": "terminal.ansiRed"
      },
      "isBackground": true
    },
    {
      "label": "DEV ENVIRONMENT",
      "dependsOn": ["DB", "Backend", "Frontend"],
      "detail": "This task runs the development environment for the project, including the database, backend, and frontend."
    }
  ]
}
```
