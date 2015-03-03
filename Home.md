#include "EventCenter.h"

struct EventPara_even_name_1
{
    std::wstring s; 
    bool b;
    int i;
};

class A : public IEventReceiver
{
public:
    A()
    {
        BindEvent(_T("event_name_1"));
    }

    ~A()
    {
        UnbindEvent(_T("event_name_1"));
    }

    int OnEvent(std::wstring evt, const void* para)
    {
        if (evt == _T("event_name_1"))
	{
            EventPara_even_name_1 evtPara = *(EventPara_setting_onchange*)para;
            //do sth with evtPara here
            return 0;
	}
	return 0;
    }
}

## Anywhere else in the application:
EventPara_even_name_1 para = {_T("string"), true, 123};
EventSender::FireEvent(_T("event_name_1"), &para);