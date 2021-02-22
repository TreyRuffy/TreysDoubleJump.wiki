## [Check out the Javadoc](https://treyruffy.github.io/TreysDoubleJump/)

<details>
<summary>Ugly API</summary>

## My plugin includes a small API which includes:
| API Code | What it does |
| -- | -- |
| DoubleJump.getDoubleJumpTime(player) | Returns a integer the cooldown time |
| DoubleJump.isDoubleJumpEnabled(player) | Returns a boolean of if double jumping is enabled |
| DoubleJump.isGroundPoundEnabled(player) | Returns a boolean of if ground pounding is enabled |
| DoubleJump.canUseGroundPound(player) | Returns a boolean of if the player can use ground pound at that very moment |
| Flight.isFlightEnabled(player) | Returns a boolean of if flight is enabled |
| DoubleJump.setDoubleJump(player, boolean) | Sets whether the player can use double jump |
| DoubleJump.setFlight(player, boolean) | Sets whether the player can fly |
| DoubleJump.setGroundPound(player, boolean) | Sets whether the player can ground pound |

</details>

Include it in your Maven POM with:
```
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
	<dependencies>
		<dependency>
		    <groupId>com.github.TreyRuffy</groupId>
		    <artifactId>TreysDoubleJump</artifactId>
		    <version>*REPLACE WITH LATEST VERSION*</version>
		</dependency>
	</dependencies>
```

Include it in your root build.gradle with:
```
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
	dependencies {
	        implementation 'com.github.TreyRuffy:TreysDoubleJump:*REPLACE WITH LATEST VERSION*'
	}
```