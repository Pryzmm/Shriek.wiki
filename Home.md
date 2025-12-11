# What is Shriek?
Shriek is a Speech to Text API that uses Vosk models to listen to your microphone. Vosk is an open-source speech recognition toolkit which allows for the development of speech recognition models for various languages and dialects.

Using Shriek, you can listen to the user's microphone to do things in game depending on what they say.

# Setup
Shriek on its own won't do anything. It needs to be setup and called by other mods to get use out of it.

## Implementation
The first step is the implementation in your Gradle; you can use the Modrinth repository to download and use Shriek.
If a new version of Shriek releases, it may take some time for the Modrinth API to set it up.

### Fabric
```java
repositories {
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
    }
}

dependencies {
    modImplementation "maven.modrinth:shriek:1.1.2+fabric"
}
```

### NeoForge
```java
repositories {
    mavenLocal()
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
    }
}

dependencies {
    implementation "maven.modrinth:shriek:1.1.2+neoforge"
}
```

## Initialization

Once implemented, you need to download the Vosk model. This is usually activated on Initialization but can still be activated at any time.
```java
// Our initialization class
// The if statement is optional and is only here to keep Shriek as an optional dependency.
// If you want to make Shriek a required dependency, remove the if statement.
if (FabricLoader.getInstance().isModLoaded("shriek") && FabricLoader.getInstance().isModLoaded("architectury")) {
    // The string is the model to be downloaded onto the user's device. (https://alphacephei.com/vosk/models)
    EventHandler.loadVoskModel("vosk-model-small-en-us-0.15");
}
```

Finally, you'll want to register a class that will listen into the user's microphone; below is an example that will teleport the player into the sky if their message contains `sky`.

```java
// Our initialization class
if (FabricLoader.getInstance().isModLoaded("shriek") && FabricLoader.getInstance().isModLoaded("architectury")) {
    EventHandler.loadVoskModel("vosk-model-small-en-us-0.15");
    // This line calls the new class we're going to make, and will hook into our API
    MicrophoneReader.register();
}
```

```java
// Our MicrophoneReader class
public class MicrophoneReader {

    // This method hooks onto the ServerPlayerTalkEvent, and will be called any time the player speaks
    public static void playerSpeaks(ServerPlayerTalkEvent event) {
        // Check if the spoken phrase contains 'sky'
        if (event.getText().contains("sky")) {
            // Teleport the player
            event.getPlayer().teleport((ServerWorld) event.getPlayer().getWorld(), 0, 300, 0, 0f, 0f);
        }
    };

    // This is the method that is called from the Initalization class
    public static void register() {
        // This will hook our API into the playerSpeaks method
        ShriekApi.registerServerPlayerSpeechListener(MicrophoneReader::playerSpeaks);
    }
}
```

Now start up your game; if set up correctly, you should be able to teleport into the sky just by saying the word `sky`.
> [!NOTE]
> Vosk **isn't perfect**. You may need to up your microphone volume or say the phrase multiple times in order for it to properly detect what you say. You can also download more precise models, at the expense of storage.