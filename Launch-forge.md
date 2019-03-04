How to launch forge
==============================

The profile that IsForge property is true has InnerJarId property.  
This InnerJarId property means the id of base profile.  
and you have to download this base profile and set 
Find this InnerJarId in MProfileInfo[], save it in the baseProfile variable.  

Finally, download baseProfile and forgeProfile, and set BaseProfile property in MLaunchOption to baseProfile.

## Example

[CmlLibSample 프로젝트의 Form1.cs 파일](https://github.com/AlphaBs/MinecraftLauncherLibrary/blob/master/CmlLibSample/Form1.cs)  
162 ~ 213 라인을 확인하세요.

        // ENTRY POINT
        static void Main(string[] args)
        {
            var p = new Program();
            p.Start("1.7.10-Forge10.13.4.1614-1.7.10"); // start forge

            Console.ReadLine();
        }

        private void Start(string version)
        {
            Minecraft.init(Environment.GetEnvironmentVariable("APPDATA") + "\\.minecraft"); // Initialize

            MProfileInfo[] versions = MProfileInfo.GetProfiles(); // Get MProfileInfo[]
            MProfile profile = null;
            MProfile forgeProfile = null;

            foreach (var item in versions) // search startprofile
            {
                if (item.Name == version)
                {
                    profile = MProfile.Parse(item);
                    break;
                }
            }

            if (profile.IsForge) // if forge
            {
                foreach (var item in versions) // search baseprofile
                {
                    if (item.Name == profile.InnerJarId)
                    {
                        forgeProfile = MProfile.Parse(item);
                        break;
                    }
                }

                DownloadGame(forgeProfile, true); // download baseprofile
            }

            DownloadGame(profile, !profile.IsForge); // download startprofile. if profile.IsForge is true, don't download resource file.

            MLaunchOption option = new MLaunchOption() // set options
            {
                BaseProfile = forgeProfile,
                StartProfile = profile,
                JavaPath = "java.exe", // javapath
                MaximumRamMb = 4096, // maxram
                Session = MSession.GetOfflineSession("tester123") // test session
            };

            MLaunch launch = new MLaunch(option);
            launch.GetProcess().Start(); // launch
        }

        private void DownloadGame(MProfile profile, bool downloadResource = true) // download game files
        {
            MDownloader downloader = new MDownloader(profile);
            downloader.ChangeFile += Downloader_ChangeFile;
            downloader.ChangeProgress += Downloader_ChangeProgress;
            downloader.DownloadAll(downloadResource);
        }

        private void Downloader_ChangeProgress(object sender, System.ComponentModel.ProgressChangedEventArgs e)
        {
            Console.WriteLine(e.ProgressPercentage);
        }

        private void Downloader_ChangeFile(DownloadFileChangedEventArgs e)
        {
            Console.WriteLine("Now Downloading : {0} - {1} ({2}/{3})" , e.FileKind, e.FileName, e.CurrentValue, e.MaxValue);
        }

