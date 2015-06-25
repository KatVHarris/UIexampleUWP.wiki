<h3>Split View</h3>

Split view is UWP's Hamburger menus. There are four styles of menu that you can choose from. Here's how you add it to your code. 

The first part is to add a button that will pull out the menu. 

    `        <RelativePanel Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
            <Button Name="SplitViewButton" Background="Transparent" Padding="0,-6" Margin="12" Click="SplitViewButton_Click">
                <FontIcon FontFamily="{ThemeResource ContentControlThemeFontFamily}" Glyph="&#x2261;" FontSize="32" Margin="0,-8,0,0"/>
            </Button>
            <TextBlock Style="{ThemeResource SubheaderTextBlockStyle}" Text="APP Title Goes Here" 
                   RelativePanel.RightOf="SplitViewButton" />
            </RelativePanel>`    

Next lets add the Split View. In all Split views your menus will exist in a SplitView.Pane xaml object. 

    `        <SplitView x:Name="MySplitView" PaneBackground="{ThemeResource ApplicationPageBackgroundThemeBrush}" OpenPaneLength="200"
                   RelativePanel.AlignRightWithPanel="True" RelativePanel.AlignLeftWithPanel="True" RelativePanel.Below="SplitViewButton">
            <SplitView.Pane>
                <RelativePanel>
                    <!-- Static Relativepanel, substitutes nested stackpanel or grid with rows/columns for this simple scenario -->
                    <AppBarButton x:Name="BackgroundButton" Icon="Pictures"/>
                    <TextBlock Text="Background"  
                               RelativePanel.RightOf="BackgroundButton" />
                    <AppBarButton x:Name="LockButton" Icon="SetLockScreen" 
                                  RelativePanel.Below="BackgroundButton"/>
                    <TextBlock Text="Lock screen"  
                               RelativePanel.RightOf="LockButton" RelativePanel.Below="BackgroundButton"  />
                    <AppBarButton x:Name="CameraButton" Icon="Camera" 
                                  RelativePanel.Below="LockButton" />
                    <TextBlock Text="Camera"  
                               RelativePanel.RightOf="CameraButton" RelativePanel.Below="LockButton" />
                </RelativePanel>
            </SplitView.Pane>
         </SplitView>`

Now we need to move the Relative Panel we made before with the ScrollViewer into our SplitView so that they can be inline with each other. 

