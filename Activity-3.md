<h3>Adaptive Layout</h3>

State Triggers and Adaptive Triggers are the two ways to do this. In this Example I'll show state triggers to adjust the layouts as the view width decreases. 

First we need to add a Visual State Manager to the bottom of our code, within the Page tag. 

        <VisualStateManager.VisualStateGroups>
            <!-- Visual states reflect the application's window size -->
            <VisualStateGroup>
                <VisualState x:Name="WideLayout">
     
                </VisualState>

                <VisualState x:Name="NarrowLayout">

                </VisualState>
            </VisualStateGroup>
        </VisualStateManager.VisualStateGroups>

Next we need to define what our States are and what happens to the layout as a result of changing states. 

    <VisualStateManager.VisualStateGroups>
            <!-- Visual states reflect the application's window size -->
            <VisualStateGroup>
                <VisualState x:Name="WideLayout">
                    <VisualState.StateTriggers>
                        <AdaptiveTrigger MinWindowWidth="900" />
                    </VisualState.StateTriggers>
                    <VisualState.Setters>
                        <Setter Target="MySplitView.DisplayMode" Value="Inline" />
                        <Setter Target="MySplitView.IsPaneOpen" Value="True" />   
                    </VisualState.Setters>
                </VisualState>

                <VisualState x:Name="NarrowLayout">
                    <VisualState.StateTriggers>
                        <AdaptiveTrigger MinWindowWidth="0" />
                    </VisualState.StateTriggers>
                    <VisualState.Setters>
                         <Setter Target="MySplitView.DisplayMode" Value="Overlay" />
                         <Setter Target="MySplitView.IsPaneOpen" Value="False" /> 
                    </VisualState.Setters>
                </VisualState>
            </VisualStateGroup>
     </VisualStateManager.VisualStateGroups>    

In my Visual State Set Trigger I Targeted the SplitView Pane, and adjusted it's display mode so it doesn't push our content to the right. Becuase we are setting the Split View's Display mode in the State Triggers we need to remove it from the inline statement of the <SplitView> to avoid confusion. 


Test it on phone and desktop and the views should adjust accordingly. 
