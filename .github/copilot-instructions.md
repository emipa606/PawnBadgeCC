# GitHub Copilot Instructions for PawnBadge-Collection Mod

## Mod Overview and Purpose

The PawnBadge-Collection mod is an update and combination of multiple badge mods for the game RimWorld. It allows players to select active sets of badges from the mod options menu. The mod includes several themed badge sets, such as Star Wars, Texas Redhawks Command and Conquer Brotherhood of Nod, Command and Conquer Global Defense Initiative, and WWII German Army.

## Key Features and Systems

The key features of the PawnBadge-Collection mod include:

- **Badge Selection:** Players can choose from multiple sets of badges from the mod options menu.
- **Customizable Badges:** Users can add their own badge sets by leaving comments on the mod page.
- **Transparent Badge Variants:** The mod includes transparent versions of GDI and Nod badges, thanks to user fallout me.

The main systems of the mod include:

- **Settings Management:** The mod settings are managed through the PawnBadgeCCSettings class, which handles exposing data and writing settings to disk.
- **Badge Set Visibility:** The mod supports toggling the visibility of different badge sets using the setBadgeSetVisibility method.
- **Badge Update:** The mod updates the badges based on the selected set using the UpdateBadges method.

## Coding Patterns and Conventions

The coding patterns and conventions followed in the PawnBadge-Collection mod include:

- **C# Naming Conventions:** The mod follows standard C# naming conventions, such as PascalCase for class names and camelCase for method and variable names.
- **Modding Best Practices:** The mod adheres to best practices for RimWorld modding, such as using Harmony patches and XML integration where necessary.
- **Documentation:** The mod includes documentation for each method and class, using XML comments and inline comments where appropriate.

## XML Integration

The PawnBadge-Collection mod does not include any XML files, but it does rely on XML integration from other mods. Specifically, it depends on the SaucyPigeon.PawnBadge mod, which provides the necessary XML definitions for the badges.

## Harmony Patching

The PawnBadge-Collection mod uses Harmony patching to modify the game's behavior. Harmony is a popular modding framework for RimWorld that allows modders to modify the game's code without altering the original files.

## Suggestions for Copilot

To help generate useful code for the PawnBadge-Collection mod, GitHub Copilot should:

- **Understand RimWorld Modding:** Copilot should have a good understanding of the RimWorld modding API, including Harmony patches and XML integration.
- **Familiarize with the Mod Codebase:** Copilot should be familiar with the PawnBadge-Collection mod's codebase, including the classes and methods used for settings management and badge updates.
- **Generate Relevant Code Snippets:** Copilot should generate code snippets that are relevant to the mod's functionality, such as Harmony patches for modifying game behavior or XML integration for defining new badges.

## Example Usage

### Example Harmony Patch

csharp
[HarmonyPatch(typeof(PawnRenderer), "DrawBadge")]
public static class PawnRenderer_DrawBadge_Patch
{
    public static void Postfix(PawnRenderer __instance, ref Texture2D ___badgeIcon)
    {
        if (PawnBadgeCCMod.activeBadgeSet == null)
        {
            return;
        }

        ___badgeIcon = PawnBadgeCCMod.activeBadgeSet.GetBadgeIcon();
    }
}


### Example XML Integration

xml
<Defs>
    <BadgeSetDef>
        <label>Imperial Army</label>
        <description>A badge set for Imperial Army pawns.</description>
        <badgeIcons>
            <li>ImperialArmyBadge.png</li>
        </badgeIcons>
    </BadgeSetDef>
</Defs>


## Conclusion

The PawnBadge-Collection mod is a popular RimWorld mod that allows players to select active sets of badges from the mod options menu. It relies on Harmony patching and XML integration from other mods and follows best practices for RimWorld modding. To help generate useful code for the mod, GitHub Copilot should have a good understanding of the RimWorld modding API and be familiar with the mod's codebase.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Temporary files

- Do not create temporary files, build output, test artifacts, or Copilot session
  folders inside the mod root.
- Store temporary artifacts under `%USERPROFILE%\CopilotTemp\[modname]`.
- Direct build and test output there as well, without changing project settings.
- Clean up task-specific temporary artifacts when finished.

## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

