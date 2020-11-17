## Adding Liel's Utils to your project
To add Liel's Utils to your project, you need to add it to your maven dependencies as such:
```xml
<!-- LielsUtils -->
    <repository>
        <id>lielamar-api</id>
        <url>https://api.lielamar.com/repository/maven-public/</url>
    </repository>
...
    <dependency>
        <groupId>com.lielamar</groupId>
        <artifactId>PacketManager</artifactId>
        <version>1.0.8</version>
        <scope>compile</scope>
    </dependency>
```

## Sending an Action Bar packet
```java
    PacketManager.sendActionBar(player, ChatColor.GREEN + "Hello!");
```

## Sending a Title packet
```java
    PacketManager.sendTitle(player, ChatColor.GREEN + "Title", ChatColor.WHITE + "Subtitle");
```

## Sending a Particle packet
```java
    PacketManager.sendParticle(player, ParticleEffect.HEART, player.getLocation().getX(), player.getLocation().getY(), player.getLocation().getZ(), 0, 0, 0, 1F, 20);
```

## Sending a Custom Packet
```java
    PacketManager.sendPacket(player, new PacketPlayOutAnimation());
```

## Registering and Unregistering a Custom Entity
```java
    PacketManager.registerEntity("customzombie", 54, EntityZombie.class, CustomZombie.class);
    PacketManager.unregisterEntity("customzombie", 54, EntityZombie.class, CustomZombie.class);
```