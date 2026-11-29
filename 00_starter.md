# Repository Reference: `media-production-editing-guide`

## Complete Folder & File Structure

```text
media-production-editing-guide/
├── README.md                                        # Main index & quick links to all guides
│
├── 01_Pre_Production_Checklists/                    # Messages & gear lists to share before shoots
│   ├── Photographer_Camera_Lighting_Checklist.md    # Ready-to-send WhatsApp messages (camera, FPS, lights)
│   ├── Event_Shot_Lists/
│   │   ├── Cover_Song_Shot_List.md                  # Multi-location FPS & lighting plan (Day/Night, Indoor/Outdoor)
│   │   └── Wedding_Reception_Checklist.md           # Highlights vs. full traditional ritual settings + HDD prep
│   └── Final_Delivery_Specs.md                      # 4K master & 1080p WhatsApp/Instagram delivery checklist
│
├── 02_Camera_And_Lighting_Guides/                   # Technical reference notes ("What & Why")
│   ├── Video_Codecs_Containers_Formats.md           # Delivery (H.264/H.265), Editing (ProRes/DNxHR) & Cinema RAW
│   ├── Frame_Rates_And_50Hz_Shutter_Rule.md         # 25fps (1/50s) & 50fps (1/100s) India 50Hz anti-flicker guide
│   ├── Sony_XML_Metadata_Reference.md               # Tag-by-tag breakdown of Sony FX3 NonRealTimeMeta XML files
│   └── Lighting_Modifiers_Setup.md                  # COB LEDs + softboxes, bi-color, diffusers, reflectors & NDs
│
├── 03_Editing_And_Post_Production/                  # Laptop performance, color & export workflows
│   ├── Proxy_Workflow_Low_Spec_Laptop.md            # Fixing 4K 10-bit 4:2:2 H.264 lag on U-series CPUs (i5-10210U)
│   ├── Color_Grading_Log_To_Rec709.md               # Converting flat S-Log3 / C-Log / N-Log into natural Rec. 709
│   ├── Audio_Sync_And_Export_Presets.md             # Syncing external lapel/mixer audio & final render settings
│   └── Photo_Editing_Lightroom_Skin_Tones.md        # Stills color grading, exposure & skin-tone balance
│
└── 04_Sample_Metadata_And_Assets/                   # Small reference files (never upload large videos)
    └── Sample_Sony_FX3_Metadata.xml                 # Sample Sony FX3 sidecar XML metadata file
```

---

## Quick Setup Commands (Git / Terminal)

```bash
mkdir -p media-production-editing-guide/01_Pre_Production_Checklists/Event_Shot_Lists \
         media-production-editing-guide/02_Camera_And_Lighting_Guides \
         media-production-editing-guide/03_Editing_And_Post_Production \
         media-production-editing-guide/04_Sample_Metadata_And_Assets
```

---

## Repository Rules
1. **No Large Video Files:** Never commit `.MP4`, `.MOV`, or RAW camera files to GitHub (keep videos on an external SSD/HDD).
2. **Allowed Assets Only:** Store `.md` guides, `.xml` metadata samples, `.cube` LUT files, and small screenshots.
3. **GitHub Web Folder Shortcut:** To create a folder directly on GitHub, click **Add file → Create new file** and type `Folder_Name/File_Name.md` (typing `/` creates the folder automatically).
