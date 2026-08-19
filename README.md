<p align="center">
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/headers/active-directory-1.jpg" alt="Active Directory"/>
</p>

<h1>Active Directory Inside VirtualBox 💿 - Group Policy Objects</h1>
Group Policy is how a domain enforces behaviour rather than just controlling access. This lab creates two GPOs — one that pushes a specific desktop background onto the Engineering OU, and a second that stops those users changing it back. Both get verified from the client side by logging in as a user inside the OU and a user outside it. <br /> (Link Back to Main Project Contents Page is at the Bottom of this Repo)

<h2>What a GPO Actually Is</h2>

A Group Policy Object is a collection of policy settings that control how a system behaves — for a user, a group of users, or a computer. Active Directory links GPOs to domains or OUs, and from that point the policy actively manages everything inside them.

Typical uses:

- Limiting access to PowerShell or Command Prompt
- Controlling whether removable media like USB drives can be connected
- Changing the wallpaper
- Setting password policies such as expiration or minimum length
- Setting screen lockout times

The example built here is a desktop background enforced on the Engineering department, then locked so it cannot be changed. It is a deliberately visible policy — you can see instantly whether it applied, which makes it a good one to learn on.

<h2>Environments and Technologies Used</h2>

- Lenovo IdeaPad 5 Pro 16" AMD Ryzen 7, 16GB RAM
- Oracle VirtualBox
- Windows Server 2022 domain controller
- Windows 11 workstation joined to the domain
- Group Policy Management Console
- Group Policy Management Editor
- NETLOGON network share

<h2>Operating Systems Used</h2>

- Local Windows 11 Home
- Windows Server 2022 Evaluation (Virtual Machine)
- Windows 11 (Virtual Machine, domain-joined workstation)

<h2>List of Prerequisites</h2>

- Departmental OUs and users from [Part 5 - Organisational Units, Groups and File Shares](https://github.com/wahidonchain/Organisational-Units-Groups-And-File-Shares)
- Domain administrator access
- An image file to use as the enforced background

<h2>Installation, Setup, Resource Setup, Executing Functions</h2>

1. Starting with the image itself — made in MS Paint and saved as a JPG on the desktop for convenience.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__1.-Permissions-for-changing-Desktop-Bg---For-ease-use-MS-Paint---Save-JPG-on-desktop.jpg" alt="Creating the background image in MS Paint"/>
</p>
<br />

2. The image needs to live somewhere every client can reach, so it goes into an existing network share. NETLOGON is the natural choice — it exists on every domain controller and every domain member can already read it.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__2.-the-next-step-will-be-to-move-this-image-into-an-existing-network-share-folder---we-will-use-NETLOGON-.jpg" alt="Choosing NETLOGON as the location for the image"/>
</p>
<br />

3. Right click and Open Share to get into the network folder.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__3.-right-click-and-open-share-to-open-the-network-folder.jpg" alt="Opening the NETLOGON share"/>
</p>
<br />

4. Image now sitting in the network folder on the server.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__4.-Now-have-the-image-saved-on-the-network-folder-in-the-Server-VM.jpg" alt="Image saved to the network share"/>
</p>
<br />

5. Copying it as a path, since the GPO needs the UNC path rather than a local one. A local path would only work on the server itself.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__5.-Now-copy-as-path-so-we-can-use-the-path-when-creating-the-GPO.jpg" alt="Copying the network path to the image"/>
</p>
<br />

6. Opening Group Policy Management from the Tools menu in Server Manager.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__6.-to-begin-setting-the-policy-go-to-GP-Management-in-the-tools-menu-of-server-management.jpg" alt="Opening Group Policy Management"/>
</p>
<br />

7. Navigating to the Engineering OU and creating a GPO linked to it. Linking at OU level rather than domain level is what keeps the policy scoped to the department it is meant for.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__7.-inside-group-policy-management-navigate-to-the-engineering-OU-since-we-are-creating-a-GPO-for-that%2C-r-click-and-create-a-GPO.jpg" alt="Creating a GPO linked to the Engineering OU"/>
</p>
<br />

8. Right click the new GPO and Edit to open the Group Policy Management Editor.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__8.-Next-right-clikc-the-newly-made-GPO-and-choose-edit.jpg" alt="Opening the GPO for editing"/>
</p>
<br />

9. Navigating to the desktop wallpaper setting and opening it.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__9.-navigate-to-the-following-setting-and-double-click-it-.jpg" alt="Locating the desktop wallpaper policy setting"/>
</p>
<br />

10. Every policy has a comment box explaining exactly what it does and what format it expects — worth reading rather than guessing, since several wallpaper-related settings look similar but behave differently.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__10.-Follow-the-instructions-in-the-comment-box-of-the-Policy---click-apply-and-ok.jpg" alt="Configuring the wallpaper policy using the guidance in the comment box"/>
</p>
<br />

11. The policy now showing as active in the editor.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__11.-We-can-now-see-the-Policy-active-in-GP-Management-Editor.jpg" alt="Policy active in the Group Policy Management Editor"/>
</p>
<br />

12. And confirmed against the Engineering OU in the Group Policy Management console.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__12.-For-further-confirmation-we-can-see-the-policy-set-in-the-engineering-OU-in-GP-Management-console.jpg" alt="Policy linked to the Engineering OU"/>
</p>
<br />

13. Logging into the workstation as Jane, who sits in Engineering.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__13.-Now-logging-in-as-Jane%2C-member-of-Engineering-Team.jpg" alt="Logging in as a user in the Engineering OU"/>
</p>
<br />

14. Her background is set automatically, without her doing anything. That is Group Policy applying at login.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__14.-background-for-Jane-automatically-set-to-our-image-because-Jane-is-in-the-engineering-team.jpg" alt="Enforced desktop background applied to the Engineering user"/>
</p>
<br />

15. Logging in as Jim, who is not in Engineering — normal desktop, no policy applied. This is the confirmation that the scope is working correctly, and it matters as much as the positive test.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__15.-logged-in-as-Jim-the-desktop-background-is-normal-as-he-is-not-in-the-engineering-team.jpg" alt="No policy applied to a user outside the OU"/>
</p>
<br />

16. Creating a second GPO, this time to stop Engineering users changing the background at all. Setting something and preventing it being changed are two separate policies.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__16.-Now-creating-a-new-GPO-to-set-permissions-so-nobody-in-the-engineering-team-can-change-the-desktop.jpg" alt="Creating a second GPO to lock the desktop background"/>
</p>
<br />

17. Navigating to the relevant policy.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__17.-Navigate-to-the-following-policy-via-the-following-menus.jpg" alt="Navigating to the desktop lock policy"/>
</p>
<br />

18. Enabling it.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__18.-Enable-this-policy.jpg" alt="Enabling the desktop lock policy"/>
</p>
<br />

19. Back as Jane, the option to change the background is now unavailable. Both policies working together — one enforcing the setting, one removing the ability to override it.
<p>
<img src="https://raw.githubusercontent.com/wahidonchain/Operating-Systems-With-VirtualBox/main/images/AD__6.-GPOs__19.-Unable-to-change-desktop-background-now-as-Jane-user-because-of-Desktop-Lock-Policy.jpg" alt="Desktop background locked for the Engineering user"/>
</p>
<br />

<h2>Outcome</h2>

Two Group Policy Objects linked to a single OU, both verified from the client side. One enforces a desktop background pulled from a network share, the other prevents users changing it — and neither affects users outside the OU, which is the behaviour that makes Group Policy useful rather than blunt.

<p>
LINK BACK TO THE MAIN PROJECT CONTENTS PAGE - https://github.com/wahidonchain/AD-Inside-Virtualbox
</p>
