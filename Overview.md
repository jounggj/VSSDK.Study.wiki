• VSSDK Samples
	○ https://github.com/Microsoft/VSSDK-Extensibility-Samples
• 
• First Extension: Custom Menu Item 추가하기
	○ New Project --> Visual C# --> Extensibility --> Command
	○ HelloWorldPackage.vsct 파일 편집
	○ Command.cs::Execute(object sender, EventArgs e) 편집
		§ message, title을 원하는 내용으로 수정
		§ VsShellUtilities.ShowMessageBox(…, message, title, …);
		§ Execute()는 해당 menu item이 선택되었을 경우 호출되는 실행 함수임
	○ --> 해당 menu item을 원하는 메뉴 위치에 어떻게 배치할 수 있는가??

• Visual Studio 2019 SDK 새 기능
	○ Synchronously autoloaded extensions warning
	○ Single, unified Visual Studio SDK: single NuGet package Microsoft.VisualStudio.SDK
	○ Editor Registration Enhancements: more broad support for editor registration
	○ Filenames
		§ editor can register that it supports specific filenames by applying the new ProvideEditorFilename attribute
		§ an editor that supports all .json files
			□ [ProvideEditorExtension(typeof(MyEditor), ".json", MyEditor.Priority)]
		§ supports a couple of well-known specific .json files
			□ [ProvideEditorFilename(typeof(MyEditor), "particular.json", MyEditor.Priority)]
			□ [ProvideEditorFilename(typeof(MyEditor), "special.json",    MyEditor.Priority)]
	○ UIContexts
		§ editor can register one or more UIContexts that represent when it's enabled
		§ example: an editor available when a C# project is open
			□ [ProvideEditorUIContext(typeof(MyEditor), KnownUIContexts.CSharpProjectContext)]

• Visual Studio 2017 SDK 새 기능
	○ VSIX v3 format
	○ Migrate extensibility project to VS2017
	○ Custom project and item templates
	○ Updated extension performance guidelines
	○ Ngen.exe: native image generator

• Extend menu and commands
	○ Add a menu to the Visual Studio menu bar
	○ Bind keyboard shortcuts to menu items
	○ Add a submenu to a menu
	○ Add a most recently used list to a submenu
	○ Create reusable groups of buttons
	○ Add icons to menu commands
	○ Change the text of a menu command
	○ Change the appearance of a command
	○ Update the user interface
	○ Localize menu commands

• Add Commands to Toolbars

• Extend and Customizing Tool Windows

• Editor and Language Service Extensions

• Extend Projects

• Extend Solutions

• Create Custom Project and Item Templates

• Extend User Settings and Options

• Extend Properties and the Property Window

• Extend Other Parts of Visual Studio

• Visual Studio User Experience Guidelines

• Address DPI Issues

• Image Service and Catalog

• Use and Provide Services

• Manager VSPackages

• Ship Visual Studio Extensions

• Inside the VS SDK
	
