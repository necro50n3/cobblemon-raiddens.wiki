# Getting Started

To add Cobblemon Raid Dens as a dependency, add these to your `build.gradle`.

```
repositories {
    maven {
        name = "Cobbled Creators Maven"
        url = "https://maven.cobbled-creators.org/releases/"
    }
}
```

<details open>
<summary><b>Common</b></summary>
<pre><code>dependencies {
    modImplementation "com.necro.asymmetric.battles:asymmetricbattles-common:&lt;version&gt;"
}</code></pre>
</details>

<details open>
<summary><b>Fabric</b></summary>
<pre><code>dependencies {
    modImplementation "com.necro.asymmetric.battles:asymmetricbattles-fabric:&lt;version&gt;"
}</code></pre>
</details>

<details open>
<summary><b>NeoForge</b></summary>
<pre><code>dependencies {
    modImplementation "com.necro.asymmetric.battles:asymmetricbattles-neoforge:&lt;version&gt;"
}</code></pre>
</details>