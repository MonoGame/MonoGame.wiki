[[Tutorials|Back to Tutorials Page]]

## Creating a Game Class

This is a template for a basic Game class:

```C#
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;

namespace MyGame
{
    /// <summary>
    /// This is the main type for your game
    /// </summary>
    public class MyGame : Game
    {
        GraphicsDeviceManager graphics;
        SpriteBatch spriteBatch;

        public MyGame()
        {
            graphics = new GraphicsDeviceManager(this);
            Content.RootDirectory = "Content";
        }

        /// <summary>
        /// Allows the game to perform any initialization it needs to before starting to run.
        /// This is where it can query for any required services and load any non-graphic
        /// related content.  Calling base.Initialize will enumerate through any components
        /// and initialize them as well.
        /// </summary>
        protected override void Initialize()
        {
            // TODO: Add your initialization logic here

            base.Initialize();
        }

        /// <summary>
        /// LoadContent will be called once per game and is the place to load
        /// all of your content.
        /// </summary>
        protected override void LoadContent()
        {
            // Create a new SpriteBatch, which can be used to draw textures.
            spriteBatch = new SpriteBatch(GraphicsDevice);

            // TODO: use this.Content to load your game content here
        }

        /// <summary>
        /// UnloadContent will be called once per game and is the place to unload
        /// all content.
        /// </summary>
        protected override void UnloadContent()
        {
            // TODO: Unload any non ContentManager content here
        }

        /// <summary>
        /// Allows the game to run logic such as updating the world,
        /// checking for collisions, gathering input, and playing audio.
        /// </summary>
        /// <param name="gameTime">Provides a snapshot of timing values.</param>
        protected override void Update(GameTime gameTime)
        {
            // TODO: Add your update logic here

            base.Update(gameTime);
        }

        /// <summary>
        /// This is called when the game should draw itself.
        /// </summary>
        /// <param name="gameTime">Provides a snapshot of timing values.</param>
        protected override void Draw(GameTime gameTime)
        {
            GraphicsDevice.Clear(Color.CornflowerBlue);

            // TODO: Add your drawing code here

            base.Draw(gameTime);
        }
    }
}
```

## Running Your Game

This section explains how to integrate your main Game class in various supported platforms.

### Template for Windows game

```C#
using System;
using System.Collections.Generic;
using System.Linq;

namespace MyGame
{
    /// <summary>
    /// The main class.
    /// </summary>
    public static class Program
    {
        /// <summary>
        /// The main entry point for the application.
        /// </summary>
        [STAThread]
        static void Main()
        {
            using (var game = new MyGame())
            {
                game.Run();
            }
        }
    }
}
```

### Template for iOS system (with MonoTouch)

```C#
using MonoTouch.Foundation;
using MonoTouch.UIKit;
using Microsoft.Xna;
using Microsoft.Xna.Samples;
using Microsoft.Xna.Samples.Draw2D;

namespace Microsoft.Xna.Samples.Draw2D
{
    [Register("AppDelegate")]
    class Program : UIApplicationDelegate 
    {
        private MyGame game;

        public override void FinishedLaunching(UIApplication app)
        {
            // Fun begins..
            game = new MyGame();
            game.Run();
        }

        static void Main(string[] args)
        {
            UIApplication.Main(args, null, "AppDelegate");
        }
    }
}
```

### Template for Android system (with Mono for Android)

```C#
using Android.App;
using Android.OS;
using Microsoft.Xna.Framework;

namespace Microsoft.Xna.Samples.Draw2D
{
    [Activity(Label = "Draw2D", 
              MainLauncher = true, 
              Icon ="@drawable/icon",
              ConfigurationChanges=ConfigChanges.Orientation|ConfigChanges.Keyboard|ConfigChanges.KeyboardHidden)]
    public class Activity1 : AndroidGameActivity
    {
        protected override void OnCreate(Bundle bundle)
        {
            base.OnCreate(bundle);
            
            MyGame.Activity = this;
            var g = new MyGame();
            SetContentView(g.Window);
            g.Run();
        }
    }
}
```

### Template for MacOSX (with MonoMac)

```C#
using MonoMac.AppKit;
using MonoMac.Foundation;

namespace Microsoft.Xna.Samples.Draw2D
{
    class Program
    {
        static void Main (string[] args)
        {
            NSApplication.Init();

            using (var p = new NSAutoreleasePool()) {
                NSApplication.SharedApplication.Delegate = new AppDelegate();

                // Set our Application Icon
                NSImage appIcon = NSImage.ImageNamed("monogameicon.png");
                NSApplication.SharedApplication.ApplicationIconImage = appIcon;

                NSApplication.Main(args);
            }
        }
    }

    class AppDelegate : NSApplicationDelegate
    {
        private MyGame game;

        public override void FinishedLaunching(MonoMac.Foundation.NSObject notification)
        {
            game = new MyGame();
            game.Run();
        }

        public override bool ApplicationShouldTerminateAfterLastWindowClosed(NSApplication sender)
        {
            return true;
        }
    }
}
```

[[Tutorials|Back to Tutorials Page]]