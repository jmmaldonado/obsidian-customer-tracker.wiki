# Obsidian Customer Tracker Plugin

This plugin allows to keep track of every information you hear about every initiative for every customer in your territory.
It is intended for territory managers or any team manager that needs to keep an eye on the work their team has been doing, and ensuring no initiative is lost because it got unnoticed.

## Why this plugin ?
If you are like me, an obsidian heavy user - or an avid note taker for that matter, and a team manager with a tendency to forget everything, this plugin is for you.
I created it out of necessity, at any given moment I am managing a territory of more than 50 customers, with tens of initiatives, so whenever I have meetings with my team and I get updates of the work they are doing I write lots of notes. Skimming through the notes is not an option, and searching while easy to do, is not very convenient to get the latest information. Furthermore, what happened to that initiative we started a while ago ? More often than not, the team is overloaded and it is just natural we pay attention to the latest initiatives and the old ones may fall through the cracks

I know the way everyone takes notes is very personal and my method may not suit you, I tried to be flexible and add some settings so you can make this your own, however it relies on a specific folder organization to understand what are customers and their initiatives, and the team member updates.

## Features
- Summary table for every customer and every initiative, showing the first time you heard about it, the number of updates you have heard, how long ago was the last one, everything with backlinks to allow you to get a quick update for everything
- Quick commands to insert update headers with fuzzy search so you don't have to remember the exact way you named every initiative
- Custom code block with filters so you can add the summary table to each member note
- Side panel view with all the initiative updates, even if they are scattered in multiple files
- Add update headers for every initiative a team member has been working on to facilitate updating them with the latest info
- Quick command to reload the updates if needed (whenever a new initiative is added in order to use right away, without needing to re-open the vault)
- Statistics (WIP) for your team members

## Installation
- Get the [latest release](https://github.com/jmmaldonado/obsidian-customer-tracker/releases/latest) from the github repo and follow the instructions shown in the [Plugins mini FAQ](https://forum.obsidian.md/t/plugins-mini-faq/7737)
- Create a folder in your vault for your Customers files, we will call this the Customer Base Folder
- Create a folder in your vault for your Team Members files, we will call this the People Base Folder
- For the Journal Base Folder, you can use the existing one if you are using Daily Notes plugin, otherwise you can create a new one for your own notes

## Configuration
The default advanced settings determine the structure our customer and people notes must have in order to detect the initiatives and their updates. The following instructions will use the default RegEx, but you can change them to your liking.
You can find here some [file structure samples](https://github.com/jmmaldonado/obsidian-customer-tracker/wiki/Sample-file-structure) in the Wiki page
- Create a note for every customer / project you want to manage and add the initiatives starting with `## ` followed by the initiative name
    - You can add more information to the initiative, like a small summary if you want
    - Also some additional metadata like `status::` followed by whatever you want to say about it (lost / won / abandoned / ...)
    - Or metadata about the partner working with you `partner::` followed by your favorite partner name
    - There will be additional metadata in the future
- Create a note for every team member, add the updates starting with `##### yyyy-MM-dd` followed with the backlink to the customer initiative `[[Customer#Initiative]]`
    - To make this easier for you, once you have defined the initiatives under the customers, you can re-load them using the `Reload Customer Updates` command 
    - And add the update header using the `Add update header to current note` command as well
    - You can find both commands under `Customer Tracker` in the command palette tool
- Everything you write under that update header will be considered an update up until the next update header, or a higher level header (h1 - h4)
- For easier tracking I take general notes at the beginning of the h4 day header, and then add all the h5 update headers towards the end of that h4 day header


## Roadmap
- Gather your own updates from journal files alongside your team members' files - useful if you get your hands on an initiative too
- Fix the backlinks to the updates from journal files
- Create a single note to keep track of everything (Customer Tracker) - Currently Work In Progress
- Publish the plugin in Obsidian community